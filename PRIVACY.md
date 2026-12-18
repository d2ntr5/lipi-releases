# Lipi 개인정보 처리방침

시행일: 2026-12-19 (처음 2026-12-17)

이 글은 Lipi의 App Store판에 적용됩니다. Lipi는 맥에서 나는 영상 소리를 자막으로 바꿉니다. **개발자는 개인정보를 수집하지 않고, Lipi는 소리나 자막을 개발자에게 보내지 않습니다.** 사용자가 직접 AI 번역(Claude · Gemini)을 켠 경우에만, 받아 적은 글이 사용자의 API 키로 그 회사에 보내집니다(아래).

## 다루는 데이터

| 데이터 | 쓰는 곳 | 저장 위치 |
|---|---|---|
| 고른 앱의 소리 | 자막 만들기 | 저장하지 않음 |
| 자막(원문 · 번역) | 화면에 보이기, 파일로 남기기 | 이 Mac의 작업 폴더. 처음 값은 영화 폴더의 「Lipi 자막」 |
| 앱 설정 | 고른 대로 동작하기 | 이 Mac의 앱 설정 |
| AI 번역 API 키(켠 경우) | Claude · Gemini 번역 | 이 Mac의 키체인(앱 전용) |
| 로그(시작 · 저장 · 설정 변경 · 오류, 소리를 받은 앱의 이름표) | 문제 찾기. 자막 글은 넣지 않고 글자 수만 | 이 Mac의 앱 로그 폴더 |

- 화면 내용과 마이크 소리는 쓰지 않습니다.
- 분석 도구 · 광고 · 오류 보고가 없습니다. 데이터를 팔지 않고, 사용자가 켠 AI 번역 말고는 남에게 보내지 않습니다.
- 로그는 사용자가 「로그 내보내기…」로 직접 저장할 때만, 사용자가 고른 곳으로 나갑니다.

## AI 번역 (사용자가 켠 경우만)

설정 › 번역에서 「Claude」나 「Gemini」를 고르고 보내기에 동의하면, 문장마다 다음을 사용자의 API 키로 그 회사 서버에 보냅니다.

- 보내는 것: 받아 적은 영어 문장과 바로 앞 문장 3개(문맥용). 보내지 않는 것: 소리, 화면, 파일, 저장한 자막.
- 받는 곳: Claude는 Anthropic, Gemini는 Google. 보낸 글은 그 회사의 약관과 개인정보 처리방침([Anthropic](https://www.anthropic.com/legal/privacy) · [Google](https://policies.google.com/privacy))에 따라 처리 · 보관됩니다. Google 무료 키는 보낸 내용이 Google 서비스 개선에 쓰일 수 있습니다.
- 요금은 그 키의 계정에 청구됩니다. 개발자는 키와 보낸 글을 받거나 볼 수 없습니다.
- 처음 값은 꺼짐(Apple 번역)입니다. 설정에서 Apple 번역으로 돌리면 더 보내지 않고, 「지우기」로 키를 지웁니다.

## Apple 기능

- 음성 인식과 번역은 macOS에 들어 있는 Apple 기능을 씁니다. 필요한 모델은 macOS가 Apple에서 받습니다. 이 기능에는 [Apple의 개인정보 처리방침](https://www.apple.com/legal/privacy/)이 적용됩니다.

## 지우는 법

자막은 작업 폴더에서 지웁니다. AI 번역 키는 설정 › 번역 › 「지우기」로 지웁니다. 설정은 설정 › 화면 · 일반 › 「초기화…」, 로그는 설정 › 로그 › 「로그 초기화…」로 지웁니다. 소리 허용은 시스템 설정 › 개인정보 보호 및 보안에서 언제든 끌 수 있습니다.

## 문의

https://github.com/d2ntr5/lipi-releases/issues

---

# Lipi Privacy Policy

Effective: 2026-12-19 (first 2026-12-17)

This policy applies to the App Store version of Lipi, which turns the sound of videos playing on your Mac into subtitles. **The developer collects no personal data, and Lipi never sends audio or subtitles to the developer.** Only if you turn on AI translation (Claude or Gemini) yourself is the transcribed text sent to that company with your own API key (see below).

## Data Lipi handles

| Data | Used for | Where it is stored |
|---|---|---|
| Audio of the app you choose | Making subtitles | Not stored |
| Subtitles (original and translation) | Showing them and saving them as files | The work folder on this Mac; by default “Lipi 자막” in your Movies folder |
| App settings | Working the way you chose | The app's settings on this Mac |
| AI translation API key (if you turn it on) | Claude or Gemini translation | This Mac's keychain (app only) |
| Logs (start, save, settings changes, errors, and the identifier of the app whose audio was used) | Finding problems. Subtitle text is never logged, only its length | The app's log folder on this Mac |

- Lipi does not use the contents of your screen or your microphone.
- There are no analytics, advertising or error reporting tools. No data is sold, and nothing is shared except the AI translation you turn on yourself.
- Logs leave the app only when you export them yourself, to a place you choose.

## AI translation (only if you turn it on)

If you choose “Claude” or “Gemini” in Settings › 번역 and agree to sending, Lipi sends the following for each sentence to that company's servers with your own API key.

- Sent: the transcribed English sentence and the three sentences before it (for context). Not sent: audio, your screen, files, or saved subtitles.
- Recipient: Anthropic for Claude, Google for Gemini. The text is processed and kept under that company's terms and privacy policy ([Anthropic](https://www.anthropic.com/legal/privacy), [Google](https://policies.google.com/privacy)). With a free Google key, the content may be used to improve Google's services.
- Usage is billed to the account of the key. The developer never receives or sees your key or the text.
- It is off by default (Apple translation). Switch back to Apple translation in Settings to stop sending, and use “지우기” to delete the key.

## Apple features

- Speech recognition and translation use Apple features built into macOS, and macOS downloads the models they need from Apple. [Apple's privacy policy](https://www.apple.com/legal/privacy/) applies to those features.

## Deleting your data

Delete subtitles from the work folder. Delete an AI translation key in Settings › 번역 › “지우기”. Reset settings in Settings › 화면 · 일반 › “초기화…”, and delete logs in Settings › 로그 › “로그 초기화…”. You can turn off audio access at any time in System Settings › Privacy & Security.

## Contact

https://github.com/d2ntr5/lipi-releases/issues
