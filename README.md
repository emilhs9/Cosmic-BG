# Cosmic-BG

`cosmicbg.js` saytlar üçün hazır, tək fayllıq kosmik canvas fonudur. Heç bir paket, build prosesi və əlavə CSS tələb etmir. Faylı endirib birbaşa HTML-ə qoşmaq, ya da GitHub/CDN linki ilə istifadə etmək olar.

## Sürətli İstifadə

`cosmicbg.js` faylını HTML faylının yanına qoy və bunu əlavə et:

```html
<script src="cosmicbg.js" defer></script>
```

Bu qədər. Fon avtomatik başlayacaq.

## GitHub Linki İlə İstifadə

Faylı GitHub reposuna yüklədikdən sonra jsDelivr ilə belə istifadə et:

```html
<script src="https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/cosmicbg.js" defer></script>
```

Stabil versiya üçün GitHub tag yaratmaq daha yaxşıdır:

```html
<script src="https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@v1.0.0/cosmicbg.js" defer></script>
```

GitHub Pages istifadə edirsənsə:

```html
<script src="https://USERNAME.github.io/REPOSITORY/cosmicbg.js" defer></script>
```

`raw.githubusercontent.com` linkini birbaşa `<script>` üçün istifadə etmək məsləhət deyil; bəzi brauzerlər MIME tipinə görə bloklaya bilər.

## Parametrlərlə İstifadə

Parametrləri script tag üzərindən vermək olar:

```html
<script
  src="cosmicbg.js"
  defer
  data-theme="dark"
  data-sliding-star-density="0.7"
  data-sliding-star-count="900"
  data-shooting-star-density="1.4"
  data-shooting-star-max-count="2">
</script>
```

Ən çox istifadə olunan parametrlər:

| Parametr | Nümunə | İzah |
| --- | --- | --- |
| `data-theme` | `dark`, `light`, `auto` | Fon temasını seçir |
| `data-z-index` | `-1`, `0`, `10` | Canvas qatını idarə edir |
| `data-lift-content` | `true`, `false` | Səhifə kontentini canvas-ın üstündə saxlayır |
| `data-light-opacity` | `0.4` | Light theme zamanı canvas şəffaflığı |
| `data-sliding-star-density` | `0.7` | Sürüşən ulduz sıxlığı |
| `data-sliding-star-count` | `900` | Dəqiq sürüşən ulduz sayı. `0` avtomatikdir |
| `data-shooting-star-density` | `1.4` | Axan ulduzların çıxma sıxlığı |
| `data-shooting-star-max-count` | `2` | Eyni anda maksimum axan ulduz sayı |
| `data-shooting-star-direction` | `down-left` | Axan ulduz istiqaməti |
| `data-star-speed` | `0.8` | Ulduzların sürüşmə sürəti |
| `data-star-light` | `3` | Ulduz parlaqlığı |
| `data-star-size` | `0.8` | Ulduz ölçüsü |

`cosmicbg.js` içindəki bütün tuning dəyərlərini `data-*` formatında istifadə etmək olar. Məsələn `shootingStarMaxCount` üçün `data-shooting-star-max-count`.

## Manual Başlatma

Fonun nə vaxt başlayacağını özün idarə etmək istəyirsənsə:

```html
<script src="cosmicbg.js" data-auto-start="false" defer></script>
<script>
  window.addEventListener("DOMContentLoaded", function () {
    CosmicBg.init({
      theme: "dark",
      tuning: {
        slidingStarDensity: 0.8,
        slidingStarCount: 700,
        shootingStarDensity: 1.2,
        shootingStarMaxCount: 2
      }
    });
  });
</script>
```

## JavaScript API

Canlı olaraq parametrləri dəyişmək:

```js
CosmicBg.setTuning({
  slidingStarDensity: 0.6,
  slidingStarCount: 700,
  shootingStarDensity: 1.3,
  shootingStarMaxCount: 2
});
```

Cari parametrləri oxumaq:

```js
console.log(CosmicBg.getTuning());
```

Fonu dayandırmaq və canvas-ı silmək:

```js
CosmicBg.destroy();
```

## React / Next.js Nümunəsi

Client tərəfdə script əlavə et:

```js
useEffect(function () {
  var script = document.createElement("script");
  script.src = "https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/cosmicbg.js";
  script.defer = true;
  document.body.appendChild(script);

  return function () {
    if (window.CosmicBg) window.CosmicBg.destroy();
    script.remove();
  };
}, []);
```

## Qısa Qeydlər

- Tək fayldır: yalnız `cosmicbg.js` lazımdır.
- CSS faylı tələb etmir; lazım olan minimal style avtomatik əlavə olunur.
- `prefers-reduced-motion` aktivdirsə, hərəkəti azaldır.
- Kontent canvas arxasında qalarsa, `data-lift-content="true"` saxla və ya kontentə daha yüksək `z-index` ver.
- GitHub-da paylaşmaq üçün `cosmicbg.js`, bu README faylı və istəyə görə `LICENSE` kifayətdir.

