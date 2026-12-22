# Hi, I'm Ivan 👋

Java and Android developer from Cartagena, Colombia 🇨🇴

Systems Engineering student in my final stage. I build complete products, from the **Spring Boot** API to the web and the **Android** app, and I maintain an open-source Kotlin library published on **Maven Central**.

## 👁️ Ojo al Link

A phishing link detector: paste a link, or share it from WhatsApp, and see where it really takes you before you open it.

**[🌐 Try it live](https://ojo-al-link.onrender.com)** · [📲 Download the APK](https://github.com/IvanArroyo28/ojo-al-link/releases/latest) · [💻 Source code](https://github.com/IvanArroyo28/ojo-al-link)

[![CI](https://github.com/IvanArroyo28/ojo-al-link/actions/workflows/ci.yml/badge.svg)](https://github.com/IvanArroyo28/ojo-al-link/actions/workflows/ci.yml)

<table>
  <tr>
    <td width="72%" valign="top">
      <a href="https://ojo-al-link.onrender.com">
        <img src="ojo-al-link-web.png" alt="Ojo al Link website with the form to check a link" />
      </a>
    </td>
    <td width="28%" valign="top">
      <img src="ojo-al-link-app.png" alt="Ojo al Link Android app showing a suspicious link" />
    </td>
  </tr>
</table>

- **API:** Java 21 and Spring Boot, with 7 independent rules (brand imitation, the `@` trick, URL shorteners, IP addresses and more) that give a verdict, a score and the reasons.
- **Web:** Angular and TypeScript.
- **Android:** Kotlin, Jetpack Compose, Clean Architecture and Hilt.
- **Delivery:** Docker, GitHub Actions and automatic deploys to Render.

The free server sleeps when nobody uses it, so the first check can take about a minute.

## 📦 Open source

### [🇨🇴 colombia-kt](https://github.com/IvanArroyo28/colombia-kt)

[![Maven Central](https://img.shields.io/maven-central/v/io.github.ivanarroyo28/colombia-kt)](https://central.sonatype.com/artifact/io.github.ivanarroyo28/colombia-kt)
[![CI](https://github.com/IvanArroyo28/colombia-kt/actions/workflows/ci.yml/badge.svg)](https://github.com/IvanArroyo28/colombia-kt/actions/workflows/ci.yml)

A Kotlin library with the utilities every Colombian app ends up needing: **public holidays** (Ley Emiliani and the new 2026 holiday), **business days**, **NIT verification digit** (DIAN), **pesos** formatting and amounts in words, and **DIVIPOLA** (all departments and municipalities with their DANE codes). No dependencies, works on Android and on the server.

```kotlin
implementation("io.github.ivanarroyo28:colombia-kt:0.1.0")
```

<code>Kotlin library</code> <code>Maven Central</code> <code>Explicit API</code> <code>JUnit 5</code>
<code>GitHub Actions</code> <code>Dokka</code> · [📖 API docs](https://ivanarroyo28.github.io/colombia-kt/)

## 🚀 Featured apps

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/IvanArroyo28/Pesito-android">💲 Pesito</a></h3>
      <p>A currency converter focused on the Colombian peso. Works offline, has a home screen widget, rate alerts with notifications and a history chart with the official TRM.</p>
      <a href="https://github.com/IvanArroyo28/Pesito-android">
        <img src="https://raw.githubusercontent.com/IvanArroyo28/Pesito-android/main/docs/demo.gif" width="200" alt="Pesito demo" />
      </a>
      <p>
        <code>Offline-first</code> <code>Room</code> <code>DataStore</code> <code>WorkManager</code>
        <code>Glance widget</code> <code>Canvas</code> <code>Hilt</code> <code>Notifications</code>
      </p>
      <a href="https://github.com/IvanArroyo28/Pesito-android/releases/latest">📲 Download the APK</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/IvanArroyo28/camicalor-android">👕 CamiCalor</a></h3>
      <p>An online T-shirt store inspired by Cartagena: product catalog with search and filters, a persistent cart and a complete checkout flow.</p>
      <a href="https://github.com/IvanArroyo28/camicalor-android">
        <img src="https://raw.githubusercontent.com/IvanArroyo28/camicalor-android/main/docs/screenshots/demo.gif" width="200" alt="CamiCalor demo" />
      </a>
      <p>
        <code>Clean Architecture</code> <code>Hilt</code> <code>Room</code> <code>Retrofit</code>
        <code>Coroutines &amp; Flow</code> <code>GitHub Actions</code>
      </p>
      <a href="https://github.com/IvanArroyo28/camicalor-android/releases/latest">📲 Download the APK</a>
    </td>
  </tr>
</table>

## 🔭 What I'm working on

- Version 1.1 of [Ojo al Link](https://github.com/IvanArroyo28/ojo-al-link)
- New features for [colombia-kt](https://github.com/IvanArroyo28/colombia-kt)
- Learning cybersecurity
- Improving my English every day

## 🛠️ Tech stack

- **Languages:** Java, Kotlin, TypeScript, SQL
- **Back end:** Spring Boot, REST APIs, Bean Validation, Maven
- **Web:** Angular (basic), HTML, CSS
- **Android:** Jetpack Compose, Material 3, Navigation Compose, ViewModel, Coroutines & Flow
- **Data:** Room, DataStore, Retrofit, kotlinx.serialization
- **Background & widgets:** WorkManager, Glance, notifications
- **Architecture:** MVVM, Clean Architecture, Hilt
- **Testing & CI:** JUnit 5, MockMvc, Vitest, kotlinx-coroutines-test, GitHub Actions, Docker
- **Libraries:** Maven Central publishing (GPG signing), JitPack, Dokka
- **Tools:** Git, GitHub, IntelliJ IDEA, Android Studio

## 📫 Contact

- LinkedIn: [Ivan Arroyo](https://www.linkedin.com/in/ivan-arroyo-5257b1203/)
- Email: ivanarroyo2014@gmail.com

I'm open to **junior Java, back-end or Android** roles, remote or in Cartagena.
