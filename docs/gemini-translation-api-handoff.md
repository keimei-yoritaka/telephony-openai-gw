# Gemini翻訳API追加への引き継ぎ

作成日: 2026-12-03（日本時間）

## 次の開発の目的

ユーザーは既存機能の動作確認を完了し、次に「Google Gemini 4 translation API」を追加したいと依頼した。新しいチャットでは、既存Realtime、GPT-Live、OpenAI translation、Soniox translationを維持し、Googleの翻訳方式を独立したAgentとして選択できる構成を検討する。

「Google Gemini 4 translation API」はユーザー指定の呼称である。正式な製品名、モデルID、提供状況、接続先、認証方式、音声入出力の対応は、次のチャットで最新のGoogle公式仕様を確認する。Geminiの会話API、Live API、翻訳専用API、Cloud Translation、STT・翻訳・TTSの組合せを同一の製品・機能とみなさない。希望した名称が公式資料で確認できない場合も、別モデルへ無断で置き換えず、確認できた選択肢と相違点を提示する。

今回は引き継ぎ準備だけを行う。Google APIの追加実装は、日本語の調査・実装計画を保存してユーザー承認を得た後に進める。以前のSoniox実装・配備承認を、Google方式の仕様や実装承認として扱わない。

## Gitと作業上の制約

| 項目 | 引き継ぎ時点の状態 |
| --- | --- |
| 作業ディレクトリ | `/Users/keimei/workspace/Study/022.TelephonyOpenAI_GW` |
| 作業ブランチ | `codex/experimental` |
| Repository / origin | `https://github.com/keimei-yoritaka/telephony-openai-gw.git` |
| 文書作成開始時のHEAD | `31894f6b73383382be4be6b30395ec8541bf4b35` |
| 開始時status | 管理対象ファイルの変更なし。未追跡`bin/`のみ |
| リモート照合 | 2026-12-03に`git fetch origin codex/experimental`後、ahead / behindは0 / 0 |
| Stable | `v0.1.0`。mainへのmerge・タグ変更・新規releaseは行わない |

この引き継ぎ文書のコミットが上記HEADの後に追加されることがあるため、次のチャットでもstatus、branch、HEAD、remoteを確認する。

- 文書・説明は日本語とし、`AGENTS.md`に従う。
- `bin/`、機密設定、API key、SIP credential、実環境の接続先、SSH private key、生成native成果物を変更・commitしない。一括stageしない。
- 秘密値は環境変数またはGit管理外の実行設定に置き、例にはplaceholderを使う。確認結果には値ではなく設定の有無を出す。
- GitHub操作は`gh`認証を利用する。sandbox内で認証失敗と見えても、通信制限による場合がある。実際にtoken invalidか確認し、無効ならユーザーの再認証を待つ。
- 新APIの仕様に合わせた必要範囲の追加を行い、先に大規模な共通化やpackage全移動をしない。

## 最初に読む文書

1. `AGENTS.md`と本書。
2. [README](../README.md)、[現行設計書](system-design.md)、[draw.io](diagrams/telephony-openai-gw-design.drawio)。図は8ページで、Soniox Translation Sequenceを含む。
3. [Soniox実装計画・記録](soniox-translation-implementation-plan.md)、[日→英設定例](../config/gateway.soniox.example.yaml)、[英→日設定例](../config/gateway.soniox.en-ja.example.yaml)。
4. [OpenAI translation実装計画](realtime-translation-implementation-plan.md)、[GPT-Live実装計画](gpt-live-implementation-plan.md)。過去時点の未検証記述と今回の完了報告を区別する。
5. [RHEL更新手順](rhel-update-patch-guide.md)、[デプロイ手順](deployment-guide.md)、[voice設定](voice-settings.md)。

[additional-translation-api-handoff.md](additional-translation-api-handoff.md)はSoniox追加前の記録である。3方式のみの構成、7ページの図、provider選択未確定などの記載は現在の状態と異なるため、現行仕様は本書と設計書を優先する。

## 現行のAgent選択と互換性

各`session.<slotId>`の`voice.backend`を使用する。未指定なら従来の`openai.backend`、それも未指定なら`realtime`。両キーを明示して値が異なる場合は設定エラーとなる。

| backend | 現行の用途と設定 |
| --- | --- |
| `realtime` | 既存OpenAI音声AI応対。`openai.realtimeModel` / `openai.voice`。VAD・barge-in・送話中入力破棄はこの方式が対象 |
| `live` | GPT-Live単体の継続音声会話。`openai.liveModel` / `openai.liveVoice`。送話中も入力継続 |
| `translation` | OpenAI専用`gpt-realtime-translate`。同じ電話への翻訳音声と原文／翻訳字幕 |
| `soniox_translation` | SonioxのSTT内蔵翻訳＋TTS。日→英／英→日の片方向をスロット別に指定 |

既存`openai.backend`の値は従来の3種類を維持し、Sonioxは`voice.backend`と`soniox.*`で指定する。SonioxスロットにOpenAI keyは不要。Google追加でも、他providerのkeyやbot設定を不要なスロットへ必須化しない。

設定loaderは一般的なYAML parserではない。`session.session-5:`等の見出し配下で、`soniox.languageHints`のようなドット付きキーを使う。複数行のblock scalarや任意の多段ネストを前提にしない。instructionsは物理的に1行とし、外側の二重引用符は1組にする。重複キーは現在のloaderでは後の値が有効になるため、設定例や適用時には重複を作らない。

## 音声とセッションの共通方針

- SIP/RTPはUDP/IPv4。PCMUは内部PCM8kHz、G.722は内部PCM16kHzで、基本frameは20ms。
- 固定スロットごとに最大1通話。別スロットのqueue・API接続・字幕は分離する。
- Gateway側に「最大5スロット」という固定制限はない。追加時は`gateway.sessionIds`とスロット定義の両方が必要。SIP account、SIP port、RTP範囲を確認する。
- スロット登録数と最大同時通話数は別。PJSIP nativeのbuild値・runtime設定、API側の枠、サーバ資源に制約があり、6スロットのSIP登録成功を6同時通話の検証済みとは扱わない。
- 翻訳は同一通話への返送構成。PBX、別通話への中継、二者間の自動双方向電話通訳は実装していない。
- delegation・業務tool連携は不要。翻訳で初回挨拶や自発的なAI応対を生成しない。
- SIP切断後のcallbackで音声再生、queue再生成、session再登録をしない。字幕の生成と音声の実再生を区別する。

## Soniox追加で完了した内容

主なコミット:

- `91dda0d`: Soniox日→英Agent、設定例、設計・RHEL手順。
- `9561317`: Soniox英→日、日本語TTS・字幕、方向別の検証。
- `31894f6`: GPT-Live初回挨拶の日本語固定指示を解除。

Sonioxの方向は以下の2項目で選ぶ。voiceは翻訳先言語と別に指定し、TTSの発声言語と字幕ラベルは目的言語へ追従する。

```yaml
# 日→英
  soniox.languageHints: ja
  soniox.translationTargetLanguage: en

# 英→日（上記とは別スロット、または同じキーを置換して使用）
  soniox.languageHints: en
  soniox.translationTargetLanguage: ja
```

初期値は`stt-rt-v6`、`tts-rt-v2`、voice `Adrian`、話速`1.0`。現在の実装は上記の日英の組合せを検証し、同一言語、他言語、複数ヒントは受け付けない。

STTはmono PCM16LE / 16kHzのbinaryを送り、確定tokenは追加、未確定部分はresponseごとに置換する。目的言語の確定訳だけをTTSへ送り、未確定字幕の改訂を読み直さない。TTSは1通話1接続・同時1streamの直列処理。PCM24kHzを20ms化して通話sample rateへ戻す。

TTS単位は句読点、確定制御token、500ms、512文字が目安。待ちは10単位・4096文字、stream完了待ち60秒、Sonioxの再生queueは最大500 frame。空のnative入力frameは読み飛ばし、STTへの音声未送信時はkeepaliveする。stream間でPCM端数を誤結合しない。

切断時はSTTへ空textを送り最大15秒で残字幕・`finished`を確認し、実行中TTSはcancelして最大5秒で`terminated`を待つ。400／401／402／403は操作が必要な停止状態、429／通信断／timeout／5xx等は15→30→60秒＋jitterで再接続する。新接続へ過去音声・訳文・生成音声を再送しない。

過去にSonioxから402を受信した。公式仕様では残高または組織・projectの月次予算に関するエラーで、Gatewayは同一通話中の自動再試行を止める。その後ユーザーは日→英の成功を報告した。keyの変更・追加や、金銭的な操作をエージェントが行ったわけではない。

## GPT-Liveの言語指示修正

`LiveSession.startInitialGreeting`は以前、英語のinstructionsでも「日本語で挨拶する」という固定指示を追加していた。`31894f6`で、`bot.systemInstructions`の会話言語方針に従って挨拶する指示へ変更した。挨拶本文は`bot.initialGreeting`をそのまま渡す。

専用の言語パラメータは追加していない。「設定された会話言語」はinstructions内の言語指定を意味する。日本語の理解を無効にする機能や、非英語入力への完全な無応答を保証する仕組みも追加していない。

初回挨拶以外の`NO_DELEGATION`と想定外delegationへの応答には日本語文面が残っている。今回の修正は初回挨拶に限定しており、Google方式の追加に便乗して既存Liveの会話方針を変更しない。

## RHEL配備と動作確認の記録

直近のエージェントによる配備確認は2026-11-13であり、2026-12-03現在のサーバ状態を再取得した記録ではない。

- RHEL 8.10 / EC2、Java 21、実行ユーザー`telephonygw`。
- Repositoryの標準配置は`/opt/telephony-openai-gw`、serviceは`telephony-openai-gw`。
- 最終配備コミットは`31894f6`。当時serviceは`active`、`gateway_started`を確認し、session-1～6のSIP登録は全て200だった。
- 当時の実行設定は`/etc/telephony-openai-gw/gateway.yaml`。ユーザーが編集するGit管理外設定で、再起動前に退避し、配備時は内容を維持した。
- 過去のsession-6確認では、`gateway.sessionIds`への追加漏れ、SIP portの重複、`soniox.ttsVoice`の二重指定が見つかった。その後の配備では6スロットが読み込まれ、全6登録の成功を確認した。古い不備が現在も残ると決めつけない。
- RHELのNode.jsは当時未導入。字幕UI検証は手元で成功し、RHELではJava・設定読み込み・native binding・サービス起動を確認した。
- RHEL上にはGit管理外の認証ファイルがある。値を表示・commitせず、一括stageや削除をしない。

ユーザーは2026-12-03に「動作の確認を完了しました」と報告した。Soniox日→英の成功はそれ以前にも明示されている。最新報告のcodec別、各方向、長時間、同時通話、厳密な英語限定応答などの内訳は提示されていないため、負荷試験等を含む全条件の合格とは扱わない。

SSH接続先、SSH鍵、実際のSIP情報はRepositoryへ記録しない。次のチャットでRHEL作業が必要になった時点で、接続情報をユーザーに別途確認する。配備は対象・現在のHEAD・実行設定・通話状態を確認し、退避、検証、再起動、SIP登録まで確認する。新APIの調査段階では稼働中サーバへ変更を加えない。

## 次の変更で確認するソース

Javaの基準packageは`src/main/java/com/example/telephonygw/`。

| 対象 | 次の開発での注意 |
| --- | --- |
| `config/GatewayConfig.java`, `GatewayConfigLoader.java` | 実効backend、provider別設定・必須項目、旧設定互換。Gemini用prefix・選択値は公式仕様確認後に提案 |
| `openai/VoiceSession.java`, `VoiceSessionManager.java` | factory、通話別forwarder、開始中切断、健全性、再試行。providerごとの終了eventを区別 |
| `soniox/` | STT＋翻訳＋TTSの分離例。Googleの方式が同じであるとは仮定しない |
| `openai/TranslationSession.java`, `LiveSession.java` | 既存API固有のclock・event・終了処理を維持 |
| `openai/StreamingAudioDecoder.java`, `Pcm16Resampler.java` | 現在は必要APIを公開済み。decoderは24kHz入力を前提とするため、Googleのsample rateを確認せず流用しない |
| `media/AudioBridge.java`, `AudioQueue.java` | backend別音声方針、通話別queue、overflow、終了後callback拒否。新APIをLiveと偽装登録しない |
| `src/pjsua2/java/.../Pjsua2AudioBridgePort.java` | native入出力、20ms PCM、再生開始buffer、backend別ログ |
| `monitor/`, `src/main/resources/monitor/app.js` | `source / translation / status`、`targetLanguage`、全文snapshot・空snapshot削除とSSE／履歴競合 |
| `src/check/java/.../openai/`、`src/check/java/.../soniox/` | API不要の接続・音声・字幕・終了・異常系・逆方向の検証 |

直近のJava検証は既存45＋OpenAI translation54＋Soniox98＝197項目と共有managerの追加検証が成功した。これは前回の配備時点の結果であり、新API追加後に回帰検証する。

```sh
scripts/check-config.sh config/gateway.example.yaml
scripts/check-config.sh config/gateway.pjsua2.example.yaml
scripts/check-config.sh config/gateway.live.example.yaml
scripts/check-config.sh config/gateway.translation.example.yaml
scripts/check-config.sh config/gateway.soniox.example.yaml
scripts/check-config.sh config/gateway.soniox.en-ja.example.yaml
scripts/check-voice.sh
node src/test/js/monitor-check.cjs
GRADLE_USER_HOME="$PWD/.deps/gradle-cache" gradle --offline --no-daemon check
```

Gradleと直接コンパイルscriptは同時実行しない。過去にGradleのロック管理用socketがsandboxで拒否されたが、許可された制限外のオフライン実行では成功した。native binding確認時のOpenH264未検出警告は、音声のみの過去検証には影響しなかった。

## Google方式の調査と承認までの進め方

1. 最新のGoogle公式資料で、ユーザー指定の製品名・モデルID・提供状況を確認する。Developer APIかVertex AIか、プレビューかGAかも明確にする。
2. 翻訳専用API、会話モデルへの翻訳指示、STT＋翻訳＋TTSを区別し、入力音声・翻訳音声・原文字幕・翻訳字幕がどこから得られるか整理する。未対応機能を推測で補わない。
3. 日→英／英→日、同じ電話への返送、原文／翻訳字幕を候補とし、今回のGoogle方式で必要な方向・出力・voice・用途をユーザーと確認する。既存Sonioxの要件を自動的に新APIの確定要件にしない。
4. 言語、voice、認証、音声形式、streaming、発話区切り、接続上限、長時間接続、再接続・終了、地域・データ取扱い、料金を調べる。実APIの課金・権限・疎通は資料調査と区別する。
5. 4方式を維持する独立backend・設定例・モニター・音声queueへの影響と未確定要件を、日本語の実装計画としてMarkdownへ保存・提示する。
6. ユーザー承認後に実装する。仕様変更時は`docs/system-design.md`とdraw.ioを実装と同じ変更単位で更新する。mainへのmerge・Stableタグ変更・releaseは行わない。

## 新しいチャットの初回プロンプト案

```text
telephony-openai-gwのExperimental開発を継続してください。
作業ディレクトリは /Users/keimei/workspace/Study/022.TelephonyOpenAI_GW です。

まずgit status、branch、HEAD、remoteを確認し、AGENTS.mdと
docs/gemini-translation-api-handoff.mdを読んでください。
続けてREADME、docs/system-design.md、draw.io、Soniox／OpenAI translation／GPT-Liveの関連文書と必要なソースを確認してください。
作業ブランチはcodex/experimental、説明・文書は日本語でお願いします。

既存realtime、GPT-Live（live）、OpenAI translation、Soniox translationを維持してください。
Sonioxは日→英／英→日に対応済みです。GPT-Live初回挨拶の日本語固定指示も修正済みで、動作確認を完了しています。

次に追加したいものは「Google Gemini 4 translation API」です。
正式な製品名・モデルID・提供状況・認証方式・音声入出力は、最新のGoogle公式仕様で確認してください。
指定名が確認できない場合、別モデルへ無断で置き換えず、確認できた選択肢を提示してください。
翻訳専用API、Live会話APIへの翻訳指示、STT・翻訳・TTSの組合せを区別してください。

既存Sonioxと同様の日英／英日、同じ電話への音声返送、原文／翻訳字幕を候補に検討し、未確定の要件を整理してください。
既存4方式と共存する独立したAgentの追加方法・設定形式・既存構成への影響・検証計画をまとめてください。
delegation・業務tool連携は不要です。

まず日本語の調査・実装計画をMarkdownへ保存して提示し、私の承認後に実装してください。
仕様変更時はdocs/system-design.mdとdocs/diagrams/telephony-openai-gw-design.drawioも同時に更新してください。
mainへのマージ、Stableタグ変更、新規リリースは行わないでください。
未追跡bin/、機密設定、認証ファイル、API key、SIP credential、native成果物は変更・コミットしないでください。
この段階ではRHELの設定変更・再起動は行わず、配備が必要になった時点で接続先と適用範囲を確認してください。
```
