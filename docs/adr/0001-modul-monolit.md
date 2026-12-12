# ADR-0001: Modul monolit arxitekturası

**Status:** Təklif olunub
**Tarix:** 2026-12-12

## Kontekst
Layihə 7 həftəyə hazırlanır, komandada 3–4 nəfər var. Əsas hədəf az funksiyanı test, pipeline və konteynerlə tam bitirməkdir.

## Qərar
Tək proses kimi işləyən modul monolit seçirik. Modullar: `orders`, `couriers`, `tracking`. Modullar bir-biri ilə yalnız açıq interfeys vasitəsilə danışır.

## Nəticələr
- (+) Deploy və debug sadədir, bir `docker compose up` kifayətdir.
- (+) Verilənlər bazası tranzaksiyaları status dəyişikliyini tarixçə ilə birlikdə atomik yazmağa imkan verir.
- (−) Modulların sərhədlərini kod səviyyəsində özümüz qorumalıyıq.

## Alternativlər
Mikroservislər: bu ölçüdə layihə üçün artıq mürəkkəbdir və tapşırıq onları tövsiyə etmir.
