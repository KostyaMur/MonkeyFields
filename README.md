#MonkeyFields
[Русский](README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md)

*Доступны русский, английский и упрощённый китайский языки интерфейса.*


<h1 align="center">MonkeyFields</h1>

<p align="center">
  бесплатная портативная программа для Windows, позволяющая организовать файлы любых форматов на одном бесконечном холсте.
Вместо множества папок и открытых окон — единое пространство, в котором можно увидеть весь проект целиком.
</p>

<img width="1128" height="572" alt="Scr_02" src="https://github.com/user-attachments/assets/18e230ef-c0b2-4f09-aac0-ff5b867875b6" />

## Особенности MonkeyFields:

<br>

- `Локальная работа`. Программа не требует регистрации и облачного хранения. Ваши проекты остаются на вашем компьютере.

<br>

- `Любые файлы` на одной доске.
  <p align="left">
    <img width="330" height="180" alt="14-file-formats" src="https://github.com/user-attachments/assets/b19d47f9-6cf7-403f-8bcc-0763b4fe361d" />
  </p>

<br>

- `Портативные проекты`. Храните копии исходных файлов внутри папки проекта. Если сохранить проект в локальную папку файлообменника - можно наладить синхронизацию с между разными компьютерами.
  <p align="left">
    <img width="330" height="180" alt="download" src="https://github.com/user-attachments/assets/4bd2c69b-9e3e-4cd4-b439-715bbcb9f9f1" />
  </p>

<br>

- `Свободная организация` пространства. Объединяйте их рамками, создавайте таблицы, схемы и визуальные связи.
  <p align="left">
    <img width="330" height="180" alt="05-table" src="https://github.com/user-attachments/assets/2da31df8-7e2a-410b-9b40-92d13fc879d4" />
    <img width="330" height="180" alt="01-frame" src="https://github.com/user-attachments/assets/b6f82746-5091-4b5a-a47b-0464cdf7499a" />
  </p>

<br>

- `Референсное окно`. Отображайте доску поверх других программ в компактном режиме, чтобы нужные материалы всегда оставались перед глазами.
  <p align="left">
    <img width="330" height="180" alt="10-reference-window" src="https://github.com/user-attachments/assets/bdb7234e-0e50-4c35-9e45-3595bc467fb4" />
  </p>

<br>

- `Инструменты` для работы с идеями. Добавляйте текст, стикеры, рисунки, стрелки, эмодзи и цветовые метки.
  <p align="left">
    <img width="330" height="180" alt="03-sticker" src="https://github.com/user-attachments/assets/8725c5ac-8290-4012-8d31-1b492d3d9a1d" />
    <img width="330" height="180" alt="02-drawing" src="https://github.com/user-attachments/assets/d60dbb96-afaa-4452-b6b9-98ec57078eed" />
  <br>
    <img width="330" height="180" alt="06-reactions" src="https://github.com/user-attachments/assets/78144036-46b2-4238-868e-7c4bb9e18a50" />
    <img width="330" height="180" alt="05-table" src="https://github.com/user-attachments/assets/c8444fd6-4efe-4728-bc50-904e298576c6" />
  </p>

<br>

- `Поиск` материалов на доске.
  <p align="left">
    <img width="330" height="180" alt="08-search" src="https://github.com/user-attachments/assets/2f62d64c-43ad-4aac-9aec-3ef09bc50a44" />
  </p>

<br>

- `Предпросмотр` страниц документов.
  <p align="left">
    <img width="330" height="180" alt="docx-page-navigation" src="https://github.com/user-attachments/assets/798eca81-8bb7-4ab2-9b7a-b55edcb3a33f" />
  </p>

<br>  

- Более полный список функций вы можете посмотреть в окне программы `Инструкции`

<br>

## Скачать MonkeyFields

<br>

Распространяется бесплатно и не требует установки.

<br>

Версия 0.9.0 Beta
**Скачать программу для Windows**

<br>

**Установка:** Распакуйте ZIP-архив и запустите MonkeyFields.exe.

<br>

Обратите внимание: это предварительная версия программы. Совместимость с различными конфигурациями Windows пока проверена ограниченно, поэтому возможны ошибки.

Сообщить о проблеме можно в разделе Issues на GitHub.

---

<br>

### Автор:

<br>

Kostya Mur (Константин Муравьёв).
Разработано в 2026 году с использованием OpenAI Codex.
© 2026 Константин Муравьёв.
Бесплатное распространение при условии сохранения указания автора. Подробные условия приведены в лицензии программы.

<br>

- `MSS Separate`: separates a ComfyUI `AUDIO` stream with catalog MSS/non-VR pymss models.
- `MSS Separate List`: list-output variant of `MSS Separate`.
- `Custom MSS Separate`: separates audio with user-provided MSS models from the custom model folder.
- `Custom MSS Separate List`: list-output variant of `Custom MSS Separate`.
- `VR Separate`: separates a ComfyUI `AUDIO` stream with VR/UVR pymss models.
- `VR Separate List`: list-output variant of `VR Separate`.
- `MSS Params`: optional parameter input for `MSS Separate` and `Custom MSS Separate`.
- `VR Params`: optional parameter input for `VR Separate`.
- `Load Audio`: loads one audio file and outputs both the audio stream and the file name without extension.
- `Audio Invert Phase`: inverts audio input `a` and outputs `-a`.
- `Audio Normalize`: normalizes only when the peak is above 0 dBFS.
- `Audio Ensemble`: combines 2 to 10 audio inputs with selectable ensemble algorithms and weights.
- `Save Audio`: saves ComfyUI `AUDIO` streams as `wav`, `flac`, or `mp3`.

> [!IMPORTANT]
> Workflows created in v1.0.x are not backward-compatible with v1.1.0+ workflows due to node type renaming.


<br>

<img width="1179" height="765" alt="Scr_01" src="https://github.com/user-attachments/assets/2f04b40c-87bb-4b82-9989-b082cb704ee8" />

<br>

---

<br>

### Особенности MonkeyFields:

<br>

- Локальная работа. Программа не требует регистрации и облачного хранения. Ваши проекты остаются на вашем компьютере.

<br>

- Любые файлы на одной доске.
  <p align="left">
    <img width="330" height="180" alt="14-file-formats" src="https://github.com/user-attachments/assets/b19d47f9-6cf7-403f-8bcc-0763b4fe361d" />
  </p>

<br>

- Портативные проекты. Храните копии исходных файлов внутри папки проекта. Если сохранить проект в локальную папку файлообменника - можно наладить синхронизацию с между разными компьютерами.
  <p align="left">
    <img width="330" height="180" alt="download" src="https://github.com/user-attachments/assets/4bd2c69b-9e3e-4cd4-b439-715bbcb9f9f1" />
  </p>

<br>

- Свободная организация пространства. Объединяйте их рамками, создавайте таблицы, схемы и визуальные связи.
  <p align="left">
    <img width="330" height="180" alt="05-table" src="https://github.com/user-attachments/assets/2da31df8-7e2a-410b-9b40-92d13fc879d4" />
    <img width="330" height="180" alt="01-frame" src="https://github.com/user-attachments/assets/b6f82746-5091-4b5a-a47b-0464cdf7499a" />
  </p>

<br>

- Референсное окно. Отображайте доску поверх других программ в компактном режиме, чтобы нужные материалы всегда оставались перед глазами.
  <p align="left">
    <img width="330" height="180" alt="10-reference-window" src="https://github.com/user-attachments/assets/bdb7234e-0e50-4c35-9e45-3595bc467fb4" />
  </p>

<br>

- Инструменты для работы с идеями. Добавляйте текст, стикеры, рисунки, стрелки, эмодзи и цветовые метки.
  <p align="left">
    <img width="330" height="180" alt="03-sticker" src="https://github.com/user-attachments/assets/8725c5ac-8290-4012-8d31-1b492d3d9a1d" />
    <img width="330" height="180" alt="02-drawing" src="https://github.com/user-attachments/assets/d60dbb96-afaa-4452-b6b9-98ec57078eed" />
  <br>
    <img width="330" height="180" alt="06-reactions" src="https://github.com/user-attachments/assets/78144036-46b2-4238-868e-7c4bb9e18a50" />
    <img width="330" height="180" alt="05-table" src="https://github.com/user-attachments/assets/c8444fd6-4efe-4728-bc50-904e298576c6" />
  </p>

<br>

- Поиск материалов на доске.
  <p align="left">
    <img width="330" height="180" alt="08-search" src="https://github.com/user-attachments/assets/2f62d64c-43ad-4aac-9aec-3ef09bc50a44" />
  </p>

<br>

- Предпросмотр страниц документов.
  <p align="left">
    <img width="330" height="180" alt="docx-page-navigation" src="https://github.com/user-attachments/assets/798eca81-8bb7-4ab2-9b7a-b55edcb3a33f" />
  </p>

<br>  

- Более полный список функций вы можете посмотреть в окне программы **Инструкции**

---

<br>

### Скачать MonkeyFields

<br>

Распространяется бесплатно и не требует установки.

<br>

Версия 0.9.0 Beta
**Скачать программу для Windows**

<br>

**Установка:** Распакуйте ZIP-архив и запустите MonkeyFields.exe.

<br>

Обратите внимание: это предварительная версия программы. Совместимость с различными конфигурациями Windows пока проверена ограниченно, поэтому возможны ошибки.

Сообщить о проблеме можно в разделе Issues на GitHub.

---

<br>

### Автор:

<br>

Kostya Mur (Константин Муравьёв).
Разработано в 2026 году с использованием OpenAI Codex.
© 2026 Константин Муравьёв.
Бесплатное распространение при условии сохранения указания автора. Подробные условия приведены в лицензии программы.
