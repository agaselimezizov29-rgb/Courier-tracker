# Kuryer Çatdırılma İzləmə Sistemi

Sifarişlərin, kuryerlərin və çatdırılma statuslarının izlənməsi üçün modul monolit HTTP API.

> Semestr layihəsi — komanda: _Ad Soyad, Ad Soyad, Ad Soyad, Ad Soyad_

## Layihə nə edir?

- Sifariş yaradır və kuryerə təyin edir
- Sifarişin statusunu **status maşını** ilə idarə edir (icazəsiz keçid mümkün deyil)
- Hər status dəyişikliyini tarixçədə saxlayır

Ətraflı tələblər: [docs/user-stories.md](docs/user-stories.md)

## Bir komanda ilə işə salmaq

```bash
docker compose up
```

API: http://localhost:8000 — sağlamlıq yoxlaması: http://localhost:8000/health

## Testləri işə salmaq

```bash
pip install -r requirements-dev.txt
pytest --cov=src
```

## Modullar

| Modul | Məsuliyyət |
| --- | --- |
| `orders` | sifarişlərin yaradılması və sorğulanması |
| `couriers` | kuryerlərin qeydiyyatı və təyinat |
| `tracking` | status maşını və status tarixçəsi |

## Sənədlər

- [User story-lər](docs/user-stories.md)
- [ADR-lər](docs/adr/)
- C4 diaqramları: `docs/c4/` (əlavə olunacaq)

## Komanda qaydaları

- `main`-ə birbaşa push yoxdur. Hər dəyişiklik PR ilə gedir, başqa üzv baxır.
- PR-da AI-ın nəyi yazdığı qeyd olunur.
