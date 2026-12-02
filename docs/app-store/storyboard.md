# App Store storyboard

The order, screen and copy for each App Store screenshot, and the reason behind each one. Most shoppers see only the first two slides, so those two explain what Tutur does and why its voice is different. The last three show what parents and therapists look for next: feelings, typing and settings.

Copy is in Indonesian, the app's only language. English translations are given for reviewers. The copy avoids medical or therapy claims (App Store guideline 1.4.1).

## Story arc

| # | Beat | The parent should come away thinking |
|---|---|---|
| 1 | What it does | "My child taps pictures and the phone speaks for them." |
| 2 | What makes it different | "The voice is a real child's voice, and it works without internet." |
| 3 | Depth of vocabulary | "It covers feelings, not just requests." |
| 4 | Flexibility | "If a word is missing, I can type it." |
| 5 | Warmth and control | "It cheers my child on, and I can adjust it." |

## iPhone 6.9" (1320×2868)

| # | Slide | Screen shown | Headline | Subtitle |
|---|---|---|---|---|
| 1 | <img src="iphone-6.9/01-ketuk-gambar-anak-bicara.png" width="140" alt="Slide 1"> | Core board. Sentence "mau ini" was just spoken, and Tari cheers "Hebat!" | **Ketuk gambar, *anak bicara***<br>Tap a picture, your child speaks | Susun kalimat dari kartu bergambar, lalu dengarkan dibacakan.<br>Build a sentence from picture cards, then hear it read aloud. |
| 2 | <img src="iphone-6.9/02-suara-anak-selalu-sama.png" width="140" alt="Slide 2"> | Play board ("Main") with "bola" in the sentence | **Suara anak, *selalu sama***<br>A child's voice, always the same | Setiap kata dibacakan suara anak berbahasa Indonesia, tanpa internet.<br>Every word is read in an Indonesian child's voice, with no internet needed. |
| 3 | <img src="iphone-6.9/03-bilang-yang-dirasakan.png" width="140" alt="Slide 3"> | Feelings board ("Perasaan") with "sedih" in the sentence | **Bilang yang *dirasakan***<br>Say what you feel | Senang, sedih, capek, lapar: semuanya ada gambarnya.<br>Happy, sad, tired, hungry: each one has a picture. |
| 4 | <img src="iphone-6.9/04-kata-baru-ketik-saja.png" width="140" alt="Slide 4"> | Typing screen with "aku mau ke rumah nenek" | **Kata baru? *Ketik saja***<br>New word? Just type it | Tulis kata apa pun, Tutur membacakannya.<br>Write any word and Tutur reads it aloud. |
| 5 | <img src="iphone-6.9/05-teman-yang-ikut-bersorak.png" width="140" alt="Slide 5"> | Parent settings, with the mascot picker and Tari selected | **Teman yang ikut *bersorak***<br>A friend who cheers along | Pilih teman, atur gerakan dan pujian di menu orang tua.<br>Choose a friend and set motion and praise in the parent menu. |

## iPad 13" (2752×2064, landscape)

Slides 1, 2 and 4 match the iPhone set. Slide 3 drops the feelings board and shows typing instead, because the typing screen benefits most from the iPad's width. The last slide shows the phone layout, so iPad shoppers know the app works on both.

| # | Slide | Screen shown | Headline | Subtitle |
|---|---|---|---|---|
| 1 | <img src="ipad-13/01-ketuk-gambar-anak-bicara.png" width="220" alt="Slide 1"> | Core board, sentence "aku mau makan", Tari cheers "Hebat!" | **Ketuk gambar, *anak bicara*** | Susun kalimat dari kartu bergambar, lalu dengarkan dibacakan. |
| 2 | <img src="ipad-13/02-suara-anak-selalu-sama.png" width="220" alt="Slide 2"> | Play board, five columns | **Suara anak, *selalu sama*** | Setiap kata dibacakan suara anak berbahasa Indonesia, tanpa internet. |
| 3 | <img src="ipad-13/03-kata-baru-ketik-saja.png" width="220" alt="Slide 3"> | Typing screen, with a close-up of the text field and the Dengar and Masukkan buttons | **Kata baru? *Ketik saja*** | Tulis kata apa pun, Tutur membacakannya. |
| 4 | <img src="ipad-13/04-teman-yang-ikut-bersorak.png" width="220" alt="Slide 4"> | Parent settings: mascots, motion, praise, columns | **Teman yang ikut *bersorak*** | Pilih teman, atur gerakan dan pujian di menu orang tua. |
| 5 | <img src="ipad-13/05-juga-nyaman-di-ponsel.png" width="220" alt="Slide 5"> | The board in a phone frame | **Juga nyaman di *ponsel***<br>Comfortable on phones too | Papan yang sama, dari tablet sampai ponsel.<br>The same board, from tablet to phone. |

## Visual rules

Every slide uses the app's design tokens from `apps/app/src/theme/tokens.ts`:

- **Background:** canvas cream `#FFF8EE` with a dot pattern in `surfaceLip` `#E7DCCB`.
- **Highlight:** the key words in each headline (shown in italics above) sit on a sun-yellow `#FFC73A` marker, like the selected category tab.
- **Shapes:** a sun-yellow circle, a primary-teal `#0F7F70` ring, and small circles in the social-pink and action-green tile colours.
- **Type:** headlines in heavy Nunito in ink `#2A2836`, subtitles in Nunito in ink-soft `#5F5B6E`. Nunito is the app's body font. Baloo 2, the app's heading font, isn't available in the screenshot tool.
- **Device:** a flat ink frame, not a 3D model, to match the app's flat, chunky tiles. iPhone slides show a clean 9:41 status bar. iPad slides use an ink-outlined landscape screen because the tool's tablet frame is portrait-only.

## When to recapture

- **Slide 4 (typing):** the note "Dibacakan dengan suara anak Tutur…" appears only when the typed-word voice server is reachable. If the App Store build ships without the server, recapture this slide so it shows what reviewers will see.
- **Any slide whose screen changes:** if a board, label or setting moves in the app, recapture that slide so the screenshots match the build under review.
- **Known layout limit:** on the phone play board, "menggambar" is cut off as "menggam…". That is how the app looks at phone width today, not a screenshot error.
