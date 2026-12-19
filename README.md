<a href="https://luttechan.github.io/"><img src="./profile.png" width="100%" alt="Lutté — Jinyeong OH"></a>

<p align="center">
  <a href="https://luttechan.github.io/"><strong>Website</strong></a>　·　
  <a href="https://luttechan.github.io/note.html">Notes</a>　·　
  <a href="https://luttechan.github.io/contact.html">Contact</a>
</p>

**오진영** · 부산외국어대학교 일본어융합학부<br>
일본어를 공부하면서 입력기부터 단어 복습 도구까지 직접 만들고 있습니다.

## Projects

### <img src="./assets/lexift.svg" width="24" height="24" align="absmiddle" alt="">　[Lexift](https://github.com/luttechan/Lexift)

한글로 발음을 적으면 일본어·중국어·러시아어로 바꿔 주는 Windows 입력기입니다.

<kbd>와타시</kbd>→私　<kbd>니하오</kbd>→你好　<kbd>프리벳</kbd>→привет

### <img src="./assets/calix.svg" width="24" height="24" align="absmiddle" alt="">　Calix　[Aurora](https://github.com/luttechan/Calix) · [Vesper](https://github.com/luttechan/CalixiOS)

부산외대 Canvas에서 과제와 강의 영상의 마감일을 가져오는 학습 플래너입니다.<br>
**Aurora**(Windows)와 **Vesper**(iPhone)를 연결하면 시간표와 체크리스트가 양방향으로 동기화됩니다.

### <img src="./assets/anv.svg" width="24" height="24" align="absmiddle" alt="">　[AnkiVoice Core](https://github.com/luttechan/ANV-Core)

Anki 덱에서 단어장을 뽑아 퀴즈를 풀고, 복습 기록을 분석할 수 있습니다.

- [Deck Guard](https://github.com/luttechan/Anki-Add-on-Deck-Guard)　카드를 엉뚱한 덱에 넣기 전에 알려 줍니다.
- [Field Filter](https://github.com/luttechan/Anki-Addon-Field-Filter)　선택한 덱의 특정 필드만 검색합니다.

<details>
<summary><strong>개발 기록</strong> · Python, Rust, TypeScript, Swift</summary>

- **Windows**　Lexift와 Calix Aurora의 화면은 React와 TypeScript로, 데스크톱 앱은 Tauri와 Rust로 만들었습니다. Lexift가 일부 CPU에서 실행되지 않아 [빌드 설정을 바꾼 과정](https://luttechan.github.io/note.html?id=2026-10-27-lexift)도 기록했습니다.
- **iOS**　SwiftUI로 Calix Vesper를 개발했습니다. 같은 Wi-Fi에서 QR 코드로 PC와 iPhone을 연결할 수 있습니다.
- **Python**　Anki 애드온과 로컬 파일 암호화 도구 [Crypto Tool](https://github.com/luttechan/Crypto-Tool)을 만들었습니다.
- **WebGL**　배너의 세잎매듭은 [홈페이지의 셰이더](https://github.com/luttechan/luttechan.github.io/blob/main/sky.js)로 그렸습니다. [홈페이지](https://luttechan.github.io/)에서는 마우스를 따라 매듭이 움직입니다.

</details>

## Beyond code

통사론·형태론·비교언어학에 관심이 있습니다.

제 이야기 **LAMINAE PROJECT**에 나오는 연구원 [클로네 로랑](https://luttechan.github.io/clone.html)은 Calix의 [별빛 과수원](https://luttechan.github.io/calix/orchard/)에도 등장합니다.

<details>
<summary><strong>English</strong>　/　<strong>日本語</strong></summary>

I’m Jinyeong Oh (Lutté), a student of Japanese at Busan University of Foreign Studies. I build tools for my own studies, from typing foreign words by sound in Lexift to reviewing them in Anki. I also develop Calix for Windows and iOS.

釜山外国語大学で日本語を学んでいるオ・ジンヨン（Lutté）です。ハングルで読みを入力すると日本語・中国語・ロシア語に変換できる Lexift や、Anki での復習を助けるツール、大学の時間割と課題を管理する Calix を開発しています。

</details>
