---
name: "MEYUBA Kurumsal Tasarım Sistemi"
description: "MEYUBA Teknoloji ve Yazılım kurumsal web sitesi ve MEYUBA ProPOS ürün tanıtım arayüzleri için modern, güvenilir ve yüksek okunabilirlikli tasarım sistemi."
---

## Overview

MEYUBA Tasarım Sistemi, perakende ve küçük işletmelere yönelik profesyonel POS ve dijitalleşme yazılımları üreten MEYUBA Teknoloji ve Yazılım markasının kurumsal dijital kimliğini tanımlar. Arayüz dili; güvenilir, sade ama güçlü, yenilikçi ve kurumsal bir yazılım mühendisliği ekibinin elinden çıkmış hissiyatı verir.

Varsayılan tema **aydınlık moddur (light mode)**. Geniş beyaz ve çok açık soğuk-mavi yüzeyler (`#FFFFFF`, `#F9F9FF`), MEYUBA logosunun lacivert tipografisinden (`#071C36`) gelen yüksek kontrastlı metinlerle ve logonun kobalt mavi, turkuaz ve mor devre çizgilerinden türetilen vurgularla dengelenir. Tasarım yapay zekâ şablonu görünümünden uzak, asimetrik ve ritmik bölüm geçişleriyle, gereksiz gölge veya dekoratif parıltılar olmadan net bilgi hiyerarşisi kurar.

## Colors

Renk paleti doğrudan MEYUBA logosundan türetilmiştir:
- **Primary (`#0037B0` / `#1D4ED8`):** Ana eylem butonları, aktif navigasyon durumları ve odak halkaları için kurumsal kobalt mavisi.
- **Secondary (`#00687B` / `#73E0FD`):** MEYUBA ProPOS ürün vurguları, teknik etiketler ve yardımcı rozetler için turkuaz/camgöbeği tonları.
- **Tertiary (`#5800C0` / `#712EDD`):** Yenilikçi yazılım modülleri ve özel vurgu alanları için kontrollü mor aksan.
- **Neutral / Surface (`#F9F9FF`, `#FFFFFF`, `#071C36`):** Logodaki koyu lacivertten gelen yüksek kontrastlı gövde metinleri ve ferah kurumsal zeminler.

```yaml
colors:
  brand-navy: "#0B1F3A"
  brand-cobalt: "#1D4ED8"
  brand-cyan: "#0097B2"
  brand-violet: "#6D28D9"
  success: "#0F766E"
  warning: "#B45309"
  light:
    primary: "#0037B0"
    on-primary: "#FFFFFF"
    primary-container: "#1D4ED8"
    on-primary-container: "#CAD3FF"
    secondary: "#00687B"
    on-secondary: "#FFFFFF"
    secondary-container: "#73E0FD"
    on-secondary-container: "#006375"
    tertiary: "#5800C0"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#712EDD"
    on-tertiary-container: "#DFCDFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#071C36"
    surface: "#F9F9FF"
    surface-dim: "#C8DBFE"
    surface-bright: "#F9F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F3FF"
    surface-container: "#E7EEFF"
    surface-container-high: "#DEE8FF"
    surface-container-highest: "#D6E3FF"
    on-surface: "#071C36"
    surface-variant: "#E0E1F4"
    on-surface-variant: "#434655"
    outline: "#747686"
    outline-variant: "#C4C5D7"
    inverse-surface: "#1F314D"
    inverse-on-surface: "#ECF1FF"
    inverse-primary: "#B7C4FF"
  dark:
    primary: "#B7C4FF"
    on-primary: "#002682"
    primary-container: "#1D4ED8"
    on-primary-container: "#CAD3FF"
    secondary: "#66D5F1"
    on-secondary: "#003641"
    secondary-container: "#199EB9"
    on-secondary-container: "#00262E"
    tertiary: "#D3BBFF"
    on-tertiary: "#3F008D"
    tertiary-container: "#712EDD"
    on-tertiary-container: "#DFCDFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#00132E"
    on-background: "#D6E3FF"
    surface: "#00132E"
    surface-dim: "#00132E"
    surface-bright: "#283A56"
    surface-container-lowest: "#000E24"
    surface-container-low: "#071C36"
    surface-container: "#0C203B"
    surface-container-high: "#182A46"
    surface-container-highest: "#233551"
    on-surface: "#D6E3FF"
    surface-variant: "#434655"
    on-surface-variant: "#C4C5D7"
    outline: "#8E90A0"
    outline-variant: "#434655"
    inverse-surface: "#D6E3FF"
    inverse-on-surface: "#1F314D"
    inverse-primary: "#2151DA"
```

## Typography

Tipografi hiyerarşisi Türkçe karakter desteği tam olan üçlü bir Google Fonts ailesine dayanır:
- **Red Hat Display (`headline`):** MEYUBA logosunun geometrik karakteriyle uyumlu, güçlü ve otoriter başlıklar.
- **Commissioner (`body`):** Uzun kurumsal metinler, ürün açıklamaları ve formlar için yüksek okunabilirlikli hümanist sans-serif.
- **Spline Sans Mono (`mono`):** Barkod numaraları, sürüm etiketleri ve teknik göstergeler için.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 60px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Red Hat Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Red Hat Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

Masaüstünde maksimum `1280px` genişlikte 12 sütunlu düzenli bir ızgara, mobilde ise `16px` kenar boşluklu akışkan tek sütunlu yapı kullanılır. Tüm boşluklar `4px` ve `8px` tabanlı modüler ölçekten gelir.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-md: 64px
  section-lg: 96px
  page-margin: 24px
```

## Elevation & Depth

Derinlik, ağır gölgeler yerine **tonal yüzey katmanları** (`surface` -> `surface-container-lowest` / `surface-container-low`) ve ince, düşük kontrastlı kenarlıklar (`outline-variant`) ile sağlanır. Kartlar üzerine gelindiğinde hafif bir kenarlık belirginleşmesi ve çok yumuşak bir yükselti kullanılır. Cam efekti (glassmorphism) veya neon parıltılar kullanılmaz.

## Shapes

Keskin kurumsal ciddiyeti modern yazılım estetiğiyle birleştirmek için kontrollü yuvarlatılmış köşeler kullanılır. Butonlar ve giriş alanları `8px` (`DEFAULT`), ürün kartları `12px` (`md`), öne çıkan vitrin panelleri `16px` (`lg`) köşe yarıçapına sahiptir.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Hareketler sade, hızlı ve amaçlıdır. Yalnızca `transform`, `opacity` ve renk geçişleri canlandırılır. Dekoratif sürekli döngüler veya dikkat dağıtan animasyonlar kullanılmaz; `prefers-reduced-motion` kuralına uyulur.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Dil ve Ton:** Türkçe, kurumsal, net, abartısız ve güven verici. Yapay pazarlama klişeleri ("devrim niteliğinde", "kusursuzca dönüştürün") yerine somut iş faydaları ("hızlı barkodlu satış", "anlık stok ve cari takibi") kullanılır.
- **Doğruluk İlkesi:** Doğrulanmamış rakamlar, sahte müşteri yorumları, uydurma kuruluş tarihi veya iletişim bilgileri kesinlikle yer almaz.
- **Eylem Çağrıları:** "Gönder" veya "Tamam" yerine "Demo Talep Et", "ProPOS'u İncele", "İletişime Geç" gibi net fiil öbekleri kullanılır.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
