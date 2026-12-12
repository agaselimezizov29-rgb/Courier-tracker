# User story-lər

**Mövzu:** Kuryer çatdırılma izləməsi
**Rollar:** Müştəri, Operator (sifarişləri və kuryerləri idarə edir), Kuryer

## Çətin hissə — status maşını

Sifarişin statusu yalnız aşağıdakı icazəli keçidlərlə dəyişə bilər.

| Cari status | İcazəli növbəti statuslar |
| --- | --- |
| `YARADILDI` | `TƏYİN_EDİLDİ`, `LƏĞV_EDİLDİ` |
| `TƏYİN_EDİLDİ` | `TOPLANDI`, `LƏĞV_EDİLDİ` |
| `TOPLANDI` | `YOLDA` |
| `YOLDA` | `ÇATDIRILDI`, `UĞURSUZ` |
| `UĞURSUZ` | `TƏYİN_EDİLDİ` (yenidən cəhd) |
| `ÇATDIRILDI` | — (son status) |
| `LƏĞV_EDİLDİ` | — (son status) |

**Qaydalar**

- **R1.** Cədvəldə olmayan keçid rədd edilir (HTTP 409).
- **R2.** Son statusdan (`ÇATDIRILDI`, `LƏĞV_EDİLDİ`) heç bir keçid yoxdur. Çatdırılmış sifariş yenidən `YOLDA` ola bilməz.
- **R3.** Kuryer təyin edilmədən sifariş `TOPLANDI` ola bilməz.
- **R4.** Sifariş yalnız toplanmadan əvvəl (`YARADILDI`, `TƏYİN_EDİLDİ`) ləğv oluna bilər.
- **R5.** Hər uğurlu keçid vaxt damğası ilə tarixçəyə yazılır.

Bu qaydaların hər biri üçün ən azı bir test yazılmalıdır.

---

## US-1. Sifariş yaratmaq
**Operator kimi**, çatdırılma ünvanı və müştəri məlumatı ilə sifariş yaratmaq istəyirəm ki, çatdırılma prosesi başlasın.

**Qəbul meyarları**
- Ünvan və müştəri adı məcburidir; boşdursa API 422 qaytarır.
- Yeni sifarişin statusu `YARADILDI` olur.
- Cavabda sifarişin ID-si qaytarılır.

## US-2. Kuryer qeydiyyatı
**Operator kimi**, kuryer əlavə etmək istəyirəm ki, ona sifariş təyin edə bilim.

**Qəbul meyarları**
- Kuryerin adı və telefon nömrəsi məcburidir.
- Eyni telefon nömrəsi ilə ikinci kuryer yaradıla bilməz.

## US-3. Sifarişə kuryer təyin etmək
**Operator kimi**, sifarişə kuryer təyin etmək istəyirəm ki, çatdırılma başlaya bilsin.

**Qəbul meyarları**
- Yalnız `YARADILDI` və ya `UĞURSUZ` statusunda olan sifarişə kuryer təyin olunur.
- Təyinatdan sonra status `TƏYİN_EDİLDİ` olur.
- Mövcud olmayan kuryer ID-si üçün 404 qaytarılır.

## US-4. Sifarişin statusunu dəyişmək
**Kuryer kimi**, sifarişin statusunu yeniləmək istəyirəm ki, müştəri prosesi izləyə bilsin.

**Qəbul meyarları**
- Dəyişiklik yalnız yuxarıdakı icazəli keçidlər cədvəlinə uyğun olur.
- İcazəsiz keçid cəhdində API 409 qaytarır və status dəyişmir.
- Hər uğurlu keçid tarixçəyə yazılır.

**Ssenarilər (Given–When–Then)**

*S1. İcazəli keçid*
- **Given** sifarişin statusu `YOLDA`-dır
- **When** kuryer statusu `ÇATDIRILDI` edir
- **Then** status `ÇATDIRILDI` olur və tarixçəyə yeni qeyd əlavə olunur

*S2. Çatdırılmış sifariş yenidən yola çıxa bilməz (R2)*
- **Given** sifarişin statusu `ÇATDIRILDI`-dır
- **When** kimsə statusu `YOLDA` etməyə çalışır
- **Then** API 409 qaytarır və status `ÇATDIRILDI` olaraq qalır

*S3. Mərhələ atlamaq olmaz (R1)*
- **Given** sifarişin statusu `YARADILDI`-dır
- **When** kimsə statusu `ÇATDIRILDI` etməyə çalışır
- **Then** API 409 qaytarır və status dəyişmir

*S4. Kuryersiz toplamaq olmaz (R3)*
- **Given** sifarişə kuryer təyin edilməyib
- **When** kimsə statusu `TOPLANDI` etməyə çalışır
- **Then** API 409 qaytarır

*S5. Uğursuz çatdırılmadan sonra yenidən cəhd*
- **Given** sifarişin statusu `UĞURSUZ`-dır
- **When** operator yeni kuryer təyin edir
- **Then** status `TƏYİN_EDİLDİ` olur

*S6. Tarixçə yazılır (R5)*
- **Given** sifariş `YARADILDI` → `TƏYİN_EDİLDİ` → `TOPLANDI` keçidlərindən keçib
- **When** tarixçə sorğulanır
- **Then** üç keçid doğru ardıcıllıqla və vaxt damğası ilə qaytarılır

## US-5. Sifarişi ləğv etmək
**Operator kimi**, sifarişi ləğv etmək istəyirəm ki, lazım olmayan çatdırılma dayansın.

**Qəbul meyarları**
- Yalnız `YARADILDI` və `TƏYİN_EDİLDİ` statusunda ləğv mümkündür (R4).

**Ssenarilər**

*S7. Toplanmadan əvvəl ləğv*
- **Given** sifarişin statusu `TƏYİN_EDİLDİ`-dir
- **When** operator sifarişi ləğv edir
- **Then** status `LƏĞV_EDİLDİ` olur

*S8. Toplandıqdan sonra ləğv olunmur (R4)*
- **Given** sifarişin statusu `TOPLANDI`-dır
- **When** operator sifarişi ləğv etməyə çalışır
- **Then** API 409 qaytarır və status dəyişmir

## US-6. Sifarişin cari statusuna baxmaq
**Müştəri kimi**, sifarişimin cari statusunu görmək istəyirəm ki, nə vaxt çatacağını bilim.

**Qəbul meyarları**
- ID ilə sorğuda cari status və təyin olunmuş kuryerin adı qaytarılır.
- Mövcud olmayan ID üçün 404 qaytarılır.

## US-7. Status tarixçəsinə baxmaq
**Operator kimi**, sifarişin bütün status dəyişikliklərini görmək istəyirəm ki, problem olanda səbəbini tapım.

**Qəbul meyarları**
- Tarixçə vaxt ardıcıllığı ilə qaytarılır.
- Hər qeyddə köhnə status, yeni status və vaxt damğası olur.

## US-8. Kuryerin aktiv sifarişlərini görmək
**Kuryer kimi**, mənə təyin olunmuş aktiv sifarişləri görmək istəyirəm ki, işimi planlaya bilim.

**Qəbul meyarları**
- Yalnız `TƏYİN_EDİLDİ`, `TOPLANDI` və `YOLDA` statuslu sifarişlər qaytarılır.
- Son statusda olan sifarişlər siyahıda görünmür.
