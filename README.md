# Chaohaoyue (超好約) — LINE appointment booking system for clinics in Taiwan

Chaohaoyue is a LINE appointment service for clinics. Patients book, reschedule, cancel and check appointments in the clinic's LINE Official Account, without installing an app, and the front desk manages appointments and messages on a computer. A judgment model trained for appointments answers first, even after hours, and hands anything that needs a person to the front desk. Appointment and patient data can be linked to the clinic's existing HIS.

[Website](https://sona-orbit.github.io/chaohaoyue/) · [How the model decides](https://sona-orbit.github.io/chaohaoyue/model/) · [Data and security](https://sona-orbit.github.io/chaohaoyue/security/) · [FAQ](https://sona-orbit.github.io/chaohaoyue/support/) · [Privacy](https://sona-orbit.github.io/chaohaoyue/privacy/)

## Features

- **Judgment model**: understands a patient's message (what they want, which day, which time, which doctor, which treatment), asks only for what is missing, and acts only when it is sure. Replies are written in advance.
- **Patient side in LINE**: register once, then book, reschedule, cancel and check appointments; the menu changes with the patient's status.
- **Booking interface** for the front desk: day, week, month and list views, confirm, decline, reschedule, no-show, plus schedules, closures and treatment types.
- **Messages interface**: a panel beside the LINE chat that recognizes the patient, with hand-over and hand-back and booking right from the panel.
- **HIS integration**: match patients to medical record numbers and exchange data through a ready-made interface on the clinic computer, without replacing the HIS. It also works without an HIS.
- **Data and security**: one copy of the data in the cloud, nothing stored on the front desk computer, sensitive fields encrypted, each clinic kept separate, paired computers that can be disabled, and a log of every action.
- **Requirements**: a LINE Official Account and a computer with internet. Booking interface on Mac and Windows; messages interface on Mac.

## Guides

These articles are in Traditional Chinese.

- [When a clinic's LINE booking bot should not reply](https://sona-orbit.github.io/chaohaoyue/blog/when-a-clinic-line-bot-should-not-reply/)
- [Online booking through a clinic's LINE Official Account: how patients book and how the front desk confirms](https://sona-orbit.github.io/chaohaoyue/blog/clinic-line-official-account-online-booking/)

## About this repository

- Source of the Chaohaoyue website, served by GitHub Pages at https://sona-orbit.github.io/chaohaoyue/
- Pages in Traditional Chinese.
- Static HTML and CSS; this repository holds the generated pages only.
- Published by Sona Orbit. Issues and pull requests are turned off. For pricing, email sona.orbit.hi@gmail.com.
