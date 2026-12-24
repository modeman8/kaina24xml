# Kaina24 WooCommerce XML Feed įskiepis

Šis WordPress įskiepis:
- kas **12 val.** generuoja WooCommerce produktų XML failą,
- sukuria viešą URL: `https://jusu-domenas.lt/kaina24-feed.xml`,
- generuoja XML pagal Kaina24 pateiktą `products/product` struktūrą.

## Diegimas

1. Įkelkite failą `kaina24-xml-feed.php` į `wp-content/plugins/kaina24-xml-feed/` katalogą.
2. WordPress administracijoje aktyvuokite įskiepį.
3. Eikite į **WooCommerce → Kaina24 XML Feed**.
4. Nukopijuokite Feed URL ir pateikite Kaina24.lt sistemai.

## Laukų mapinimas

- `product[@id]` → produkto arba variacijos ID
- `title` → produkto pavadinimas (CDATA)
- `price` → WooCommerce kaina (`2` skaičiai po kablelio)
- `condition` → `new`
- `stock` → likutis (`stock_quantity`, jei nėra: `0`)
- `ean_code` → eksportuojamos prekės arba variacijos `_ean` reikšmė
- `additional_eans/ean` → `additional_eans` meta (reikšmes galima atskirti kableliu, kabliataškiu arba `|`)
- `manufacturer_code` → SKU (jei variacija neturi savo SKU, gali būti naudojamas pagrindinės prekės SKU)
- `manufacturer` → `brand` meta arba `product_brand` taksonomija
- `model` → `model` meta (fallback: SKU)
- `image_url` / `additional_images/image` → pagrindinis + galerijos paveikslėliai
- `product_url` → produkto URL
- `category_*` → pirma produkto kategorija
- `description` → description/short description (CDATA)
- `specs/spec` → produkto atributai
- `short_message` → `kaina24_short_message` meta (max 80)
- `delivery` (home/parcel/pickup) → custom meta laukai:
  - `home_delivery_days`, `home_delivery_price`
  - `parcel_delivery_days`, `parcel_delivery_price`
  - `pickup_days`, `pickup_price`

> Jei dalies custom meta nėra, naudojami saugūs numatytieji `working_days` / `price`.

## Kaip patikrinti dviejų spalvų prekės kodus

Tarkime, kad mėlynas ir juodas dėklai turi skirtingus brūkšninius kodus. Abiejų variacijų likutis teigiamas, o SKU įvestas tik prie pagrindinės prekės.

1. Sugeneruotame XML raskite abu `product` elementus pagal variacijų ID. Jų `manufacturer_code` gali sutapti, todėl vien šio lauko neužtenka spalvai atpažinti.
2. Patikrinkite kiekvieno elemento `title` ir palyginkite `ean_code` su kodu ant tos spalvos dėklo pakuotės. Sukeitus du teisingus EAN, abu kontroliniai skaitmenys vis tiek tiks.
3. Jei `ean_code` tuščias, patikrinkite būtent tos variacijos `_ean`. Įskiepis į šį lauką nekopijuoja pagrindinės prekės kodo ar pirmosios `additional_eans` reikšmės.

Po pataisymo patikrinkite naujai sugeneruotą XML. Išsaugokite pradinius nulius, jei kodus perkeliate į skaičiuoklę.
