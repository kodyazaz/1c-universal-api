# 1C Universal API

1C:Enterprise bazasını REST üzərindən açan HTTP servisi, hazır genişlənmə (`.cfe`) kimi. Əsas konfiqurasiya dəyişdirilmir. [n8n-nodes-onec](https://github.com/kodyazaz/n8n-nodes-onec) node-u ilə birlikdə işləyir, istənilən REST müştərisi ilə də istifadə olunur.

*A ready-made 1C:Enterprise extension that exposes catalogs, documents and registers over REST. Companion of the `n8n-nodes-onec` n8n node.*

## İmkanlar

| Sorğu | Nə edir |
|---|---|
| `GET /GetMetadata` | soraqçaların, sənədlərin və reyestrlərin siyahısı |
| `GET /{tip}/{ad}` | qeydlər, səhifələrlə |
| `GET /{tip}/{ad}?count=TRUE` | yalnız say |
| `POST /{tip}/{ad}` | soraqça elementi yaratmaq və ya yeniləmək, sənəd yaratmaq |

`{tip}`: `Справочник`, `Документ`, `РегистрСведений`, `РегистрНакопления`. POST yalnız ilk ikisi üçündür.

GET parametrləri: `page`, `pageSize` (ən çox 200), `top`, `start`, `end` (`2026-01-31T00:00:00` formatında).

## Quraşdırma

1. [`release/UniversalApi.cfe`](release/UniversalApi.cfe) faylını endirin.
2. Bazanın ehtiyat nüsxəsini götürün.
3. Konfiquratorda: **Konfiqurasiya → Konfiqurasiya genişlənmələri → Əlavə et**, sonra faylı yükləyin və verilənlər bazasını yeniləyin.
4. **İdarəetmə → Veb-serverdə dərc**: HTTP servislərini və **genişlənmələrin HTTP servislərini** işarələyin.

Servisin ünvanı:

```
http://server/baza/hs/uapi
```

## Nümunələr

```bash
curl -u istifadeci:parol "http://server/baza/hs/uapi/GetMetadata"
```

```bash
curl -u istifadeci:parol "http://server/baza/hs/uapi/Справочник/Kontragent?page=1&pageSize=20"
```

```bash
curl -u istifadeci:parol -H "Content-Type: application/json" -d '{"Наименование": "Yeni müştəri"}' "http://server/baza/hs/uapi/Справочник/Kontragent"
```

n8n-də **1C API** credential-ının `Base URL` sahəsinə servisin ünvanını yazın.

## İşə salmazdan əvvəl bilin

- **Bütün obyektlər açıqdır.** Servisdə obyekt məhdudiyyəti yoxdur, məhdudiyyəti 1C istifadəçisinin hüquqları təyin edir. API üçün ayrıca, az hüquqlu istifadəçi yaradın.
- **HTTPS istifadə edin.** Basic autentifikasiya parolu HTTP üzərindən açıq ötürür.
- **Soraqça `Наименование` ilə tapılır.** Eyni adlı element varsa, yenilənir.
- **Sənəd dərhal təsdiqlənir** (проведение). Hər POST yeni sənəd yaradır.
- **Tapılmayan soraqça dəyəri yaradılır.** Sənəddə adı səhv yazılmış kontragent və ya mal yeni element kimi əlavə olunur.
- Böyük cədvəllərdə uzaq səhifələr yavaşlayır. `start` və `end` ilə aralığı daraldın.

Əvvəlcə bazanın surətində sınayın.

## Uyğunluq

1C:Enterprise **8.3.27.2170** platformasında, ticarət və anbar konfiqurasiyasının surətində sınaqdan keçirilib. Digər versiya və konfiqurasiyalarda hələ yoxlanılmayıb; problem olsa, [issue açın](https://github.com/kodyazaz/1c-universal-api/issues).

## Mənbə kodu

`src/` qovluğu genişlənmənin XML mənbəyidir. Servis kodu: [`Module.bsl`](src/HTTPServices/UniversalApi/Ext/Module.bsl).

## KodYaz

1C proqramlaşdırma, inteqrasiya və avtomatlaşdırma.

[kodyaz.az](https://kodyaz.az) · info@kodyaz.az · +994 10 101 31 41 (WhatsApp) · Instagram [@kodyaz_az](https://instagram.com/kodyaz_az)

Lisenziya: [MIT](LICENSE)
