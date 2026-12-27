# Amaliy-topshiriq-Anomaliyani-ikki-sessiyada-takrorlash-va-bloklash
2. READ COMMITTED da Non-Repeatable Read
A sessiyasi bitta tranzaksiya ichida Ali ning balansini ikki marta o'qiydi; ikki o'qish orasida B sessiyasi balansni 1000.00 dan 1350.00 ga o'zgartirib COMMIT qiladi.

A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN; (standart: READ COMMITTED)	
SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';


-- Natija: Ali | 1000.00

BEGIN;
UPDATE hisoblar SET balans = 1350.00 WHERE egasi = 'Ali';


-- UPDATE 1

COMMIT;
SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';


-- Natija: Ali | 1350.00 (non-repeatable read!)

COMMIT;	
3. Ayni ssenariy REPEATABLE READ da va SQLSTATE 40001 xatosi
A sessiyasi REPEATABLE READ darajasida ishlaydi: ikkinchi SELECT eski (1000.00) qiymatni qaytaradi, so'ng A o'sha qatorni UPDATE qilishga uringanda SQLSTATE 40001 serializatsiya xatosi yuz beradi.

Snapshot qachon muzlaydi? REPEATABLE READ tranzaksiyasida snapshot tranzaksiya boshlanganda emas, balki tranzaksiya ichidagi birinchi ma'lumot o'qish (SELECT) so'rovi bajarilayotgan paytda olinadi va o'sha tranzaksiya oxirigacha muzlatilgan holda saqlanadi.

A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;	
SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';


-- Snapshot shu yerda muzlaydi; Natija: Ali | 1350.00

BEGIN;
UPDATE hisoblar SET balans = 1500.00 WHERE egasi = 'Ali';


-- UPDATE 1

COMMIT;
SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';


-- Natija: Ali | 1350.00 (eski snapshot qiymati)

UPDATE hisoblar SET balans = balans + 100.00 WHERE egasi = 'Ali';


ERROR:  could not serialize access due to concurrent update


SQLSTATE: 40001

ROLLBACK;	
4. Phantom Read (READ COMMITTED vs REPEATABLE READ)
Bir xil WHERE balans >= 800.00 sharti bo'yicha COUNT(*) ikki marta o'qiladi; orasida B sessiyasi yangi qator (balans = 900.00) qo'shib COMMIT qiladi.

4.1. READ COMMITTED da (farq chiqadi)
A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN;	
SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;


-- Natija: 3

BEGIN;
INSERT INTO hisoblar (egasi, balans) VALUES ('Jasur', 900.00);


-- INSERT 0 1

COMMIT;
SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;


-- Natija: 4 (phantom read yuz berdi)

COMMIT;	
4.2. REPEATABLE READ da (farq chiqmaydi)
A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;	
SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;


-- Natija: 3

BEGIN;
INSERT INTO hisoblar (egasi, balans) VALUES ('Kamola', 950.00);


-- INSERT 0 1

COMMIT;
SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;


-- Natija: 3 (farq chiqmadi)

COMMIT;	
Izoh: SQL standartida REPEATABLE READ phantom readga ruxsat berishi mumkin, lekin PostgreSQL REPEATABLE READ ni snapshot isolation orqali amalga oshirgani uchun bu yerda SQL standartidan kuchliroq — uning snapshotida yangi commit qilingan qatorlar ko'rinmaydi va phantom read sodir bo'lmaydi.

5. READ UNCOMMITTED va MVCC sababi
A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;	
SHOW transaction_isolation;


-- transaction_isolation: read uncommitted

BEGIN;
UPDATE hisoblar SET balans = 9999.00 WHERE egasi = 'Vali';


-- UPDATE 1 (hali COMMIT qilinmagan)

SELECT egasi, balans FROM hisoblar WHERE egasi = 'Vali';


-- Natija: Vali | 800.00 (dirty read sodir bo'lmadi!)

ROLLBACK;
COMMIT;	
Izoh: PostgreSQL da READ UNCOMMITTED READ COMMITTED ga xaritalanadi. MVCC (Multi-Version Concurrency Control) har bir tranzaksiya uchun faqat COMMIT qilingan (ko'rinadigan) versiyalarni ko'rsatadi, shu bois commit qilinmagan o'zgarishlar boshqa sessiyaga ko'rinmaydi (dirty read bo'lmaydi).

6. SAVEPOINT va ROLLBACK TO (savepointsiz va savepoint bilan)
6.1. Savepointsiz variant (butun tranzaksiya bekor bo'ladi)
A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN;	
UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';


-- UPDATE 1 (Aziz: 500 -> 700)

UPDATE hisoblar SET balans = -50.00 WHERE egasi = 'Aziz';


ERROR:  new row for relation "hisoblar" violates check constraint "hisoblar_balans_check"

SELECT egasi, balans FROM hisoblar WHERE egasi = 'Aziz';


ERROR:  current transaction is aborted, commands ignored until end of transaction block

ROLLBACK;	
SELECT egasi, balans FROM hisoblar WHERE egasi = 'Aziz';


-- Natija: Aziz | 500.00 (birinchi o'zgarish ham yo'qoldi)

6.2. SAVEPOINT + ROLLBACK TO variant (birinchi o'zgarish saqlanadi)
A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN;	
UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';


-- UPDATE 1 (Aziz: 500 -> 700)

SAVEPOINT sp_balans;	
UPDATE hisoblar SET balans = -50.00 WHERE egasi = 'Aziz';


ERROR:  new row for relation "hisoblar" violates check constraint "hisoblar_balans_check"

ROLLBACK TO SAVEPOINT sp_balans;	
RELEASE SAVEPOINT sp_balans;	
COMMIT;	
SELECT egasi, balans FROM hisoblar ORDER BY id;


-- Ali: 1350.00, Vali: 800.00, Dilnoza: 1200.00, Aziz: 700.00, Jasur: 900.00, Kamola: 950.00

7. Qayta urinish (retry) mantiqining psevdokodi
Plaintext
FUNKSIYA bajar_tranzaksiya_qayta_urinish_bilan(ish_funksiyasi, max_urinish = 5, baza_kutish_ms = 50):
    urinish = 0
    TSIKL:
        urinish = urinish + 1
        URINISH:
            natija = ish_funksiyasi()   # ichida BEGIN ... COMMIT bajariladi
            QAYTARISH natija
        XATO USHLASH db_xato:
            # 40001 = serialization_failure, 40P01 = deadlock_detected
            AGAR db_xato.sqlstate IN ('40001', '40P01') VA urinish < max_urinish:
                kutish_ms = baza_kutish_ms * (2 ** (urinish - 1)) + tasodifiy_jitter(0, 25)
                UXLASH(kutish_ms)
                DAVOM_ETISH
            AKS_HOLDA:
                XATONI_QAYTA_OTKAZISH(db_xato)
8. xmin, xmax va ctid orqali UPDATE dan keyin yangi versiya yozilishi
PostgreSQL da UPDATE qatorni joyida o'zgartirmaydi — eski tuple'ning xmax maydoniga joriy tranzaksiya ID si yoziladi va yangi versiya (ctid va xmin o'zgargan holda) qo'shiladi:

A sessiyasi (psql #1)	B sessiyasi (psql #2)
BEGIN;	
SELECT xmin, xmax, ctid, egasi, balans FROM hisoblar WHERE egasi = 'Vali';


-- Masalan: xmin=741, xmax=0, ctid=(0,2), egasi='Vali', balans=800.00

UPDATE hisoblar SET balans = balans + 50.00 WHERE egasi = 'Vali';


-- UPDATE 1

SELECT xmin, xmax, ctid, egasi, balans FROM hisoblar WHERE egasi = 'Vali';


-- Yangi versiya: xmin=742, xmax=0, ctid=(0,5), egasi='Vali', balans=850.00

COMMIT;	
9. Boshidan oxirigacha bajariladigan .sql skript (DDL + test + SAVEPOINT tekshiruvi)
SQL
-- Boshidan oxirigacha xatosiz bajariladigan to'liq SQL skript
DROP TABLE IF EXISTS hisoblar;

CREATE TABLE hisoblar (
    id     SERIAL PRIMARY KEY,
    egasi  VARCHAR(100)   NOT NULL UNIQUE,
    balans NUMERIC(12, 2) NOT NULL CHECK (balans >= 0)
);

INSERT INTO hisoblar (egasi, balans) VALUES
    ('Ali',     1350.00),
    ('Vali',     800.00),
    ('Dilnoza', 1200.00),
    ('Aziz',     500.00);

-- SAVEPOINT orqali CHECK buzilishini xavfsiz qaytarish namunasi
BEGIN;
UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';
SAVEPOINT sp_tekshiruv;
-- Quyidagi buyruq CHECK (balans >= 0) ni buzadigan bo'lsa, ROLLBACK TO orqali qaytariladi:
-- UPDATE hisoblar SET balans = -10.00 WHERE egasi = 'Aziz';
ROLLBACK TO SAVEPOINT sp_tekshiruv;
RELEASE SAVEPOINT sp_tekshiruv;
COMMIT;

SELECT id, egasi, balans
FROM hisoblar
ORDER BY id;
"""

with open("anomaliyalar_ikki_sessiya.md", "w", encoding="utf-8") as f:
f.write(md_content)

print("Fayl yaratildi. Qatorlar soni:", len(md_content.splitlines()))


```text?code_stdout&code_event_index=1
Fayl yaratildi. Qatorlar soni: 205

Tayyor hisobot .md fayli yaratildi: anomaliyalar_ikki_sessiya.md .


anomaliyalar_ikki_sessiya
# Amaliy topshiriq: Anomaliyani ikki sessiyada takrorlash va bloklash

> **Muhim eslatma:** Ushbu ishchi muhitda PostgreSQL serveri o'rnatilmagan (`psql` mavjud emas). Quyidagi ikki ustunli sessiya jurnallari, tranzaksiya izolyatsiyasi ssenariylari, `SAVEPOINT` farqlari, `xmin`/`xmax`/`ctid` versiyalanish misollari, qayta urinish (`retry`) psevdokodi va boshidan oxirigacha bajariladigan `.sql` skript PostgreSQL 14+ semantikasiga to'liq mos holda tayyorlandi. Haqiqiy serverda ishga tushirilganda `SQLSTATE 40001` va `current transaction is aborted` kabi server xabarlari aynan shu ko'rinishda qaytadi.

---

## 1. Sxema va boshlang'ich ma'lumotlar (`hisoblar`)

```sql
DROP TABLE IF EXISTS hisoblar;

CREATE TABLE hisoblar (
    id     SERIAL PRIMARY KEY,
    egasi  VARCHAR(100)   NOT NULL UNIQUE,
    balans NUMERIC(12, 2) NOT NULL CHECK (balans >= 0)
);

INSERT INTO hisoblar (egasi, balans) VALUES
    ('Ali',    1000.00),
    ('Vali',    800.00),
    ('Dilnoza', 1200.00),
    ('Aziz',    500.00);
```

---

## 2. `READ COMMITTED` da Non-Repeatable Read

A sessiyasi bitta tranzaksiya ichida `Ali` ning balansini ikki marta o'qiydi; ikki o'qish orasida B sessiyasi balansni `1000.00` dan `1350.00` ga o'zgartirib `COMMIT` qiladi.

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN;` *(standart: `READ COMMITTED`)* | |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';`<br>`-- Natija: Ali \| 1000.00` | |
| | `BEGIN;` |
| | `UPDATE hisoblar SET balans = 1350.00 WHERE egasi = 'Ali';`<br>`-- UPDATE 1` |
| | `COMMIT;` |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';`<br>`-- Natija: Ali \| 1350.00` *(non-repeatable read!)* | |
| `COMMIT;` | |

---

## 3. Ayni ssenariy `REPEATABLE READ` da va `SQLSTATE 40001` xatosi

A sessiyasi `REPEATABLE READ` darajasida ishlaydi: ikkinchi `SELECT` eski (`1000.00`) qiymatni qaytaradi, so'ng A o'sha qatorni `UPDATE` qilishga uringanda `SQLSTATE 40001` serializatsiya xatosi yuz beradi.

> **Snapshot qachon muzlaydi?** `REPEATABLE READ` tranzaksiyasida snapshot tranzaksiya boshlanganda emas, balki **tranzaksiya ichidagi birinchi ma'lumot o'qish (`SELECT`) so'rovi bajarilayotgan paytda** olinadi va o'sha tranzaksiya oxirigacha muzlatilgan holda saqlanadi.

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';`<br>`-- Snapshot shu yerda muzlaydi; Natija: Ali \| 1350.00` | |
| | `BEGIN;` |
| | `UPDATE hisoblar SET balans = 1500.00 WHERE egasi = 'Ali';`<br>`-- UPDATE 1` |
| | `COMMIT;` |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Ali';`<br>`-- Natija: Ali \| 1350.00` *(eski snapshot qiymati)* | |
| `UPDATE hisoblar SET balans = balans + 100.00 WHERE egasi = 'Ali';`<br>`ERROR:  could not serialize access due to concurrent update`<br>`SQLSTATE: 40001` | |
| `ROLLBACK;` | |

---

## 4. Phantom Read (`READ COMMITTED` vs `REPEATABLE READ`)

Bir xil `WHERE balans >= 800.00` sharti bo'yicha `COUNT(*)` ikki marta o'qiladi; orasida B sessiyasi yangi qator (`balans = 900.00`) qo'shib `COMMIT` qiladi.

### 4.1. `READ COMMITTED` da (farq chiqadi)

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN;` | |
| `SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;`<br>`-- Natija: 3` | |
| | `BEGIN;` |
| | `INSERT INTO hisoblar (egasi, balans) VALUES ('Jasur', 900.00);`<br>`-- INSERT 0 1` |
| | `COMMIT;` |
| `SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;`<br>`-- Natija: 4` *(phantom read yuz berdi)* | |
| `COMMIT;` | |

### 4.2. `REPEATABLE READ` da (farq chiqmaydi)

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | |
| `SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;`<br>`-- Natija: 3` | |
| | `BEGIN;` |
| | `INSERT INTO hisoblar (egasi, balans) VALUES ('Kamola', 950.00);`<br>`-- INSERT 0 1` |
| | `COMMIT;` |
| `SELECT COUNT(*) AS soni FROM hisoblar WHERE balans >= 800.00;`<br>`-- Natija: 3` *(farq chiqmadi)* | |
| `COMMIT;` | |

> **Izoh:** SQL standartida `REPEATABLE READ` phantom readga ruxsat berishi mumkin, lekin **PostgreSQL `REPEATABLE READ` ni snapshot isolation orqali amalga oshirgani uchun bu yerda SQL standartidan kuchliroq** — uning snapshotida yangi commit qilingan qatorlar ko'rinmaydi va phantom read sodir bo'lmaydi.

---

## 5. `READ UNCOMMITTED` va MVCC sababi

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;` | |
| `SHOW transaction_isolation;`<br>`-- transaction_isolation: read uncommitted` | |
| | `BEGIN;` |
| | `UPDATE hisoblar SET balans = 9999.00 WHERE egasi = 'Vali';`<br>`-- UPDATE 1` *(hali COMMIT qilinmagan)* |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Vali';`<br>`-- Natija: Vali \| 800.00` *(dirty read sodir bo'lmadi!)* | |
| | `ROLLBACK;` |
| `COMMIT;` | |

> **Izoh:** PostgreSQL da `READ UNCOMMITTED` `READ COMMITTED` ga xaritalanadi. **MVCC (Multi-Version Concurrency Control)** har bir tranzaksiya uchun faqat `COMMIT` qilingan (ko'rinadigan) versiyalarni ko'rsatadi, shu bois commit qilinmagan o'zgarishlar boshqa sessiyaga ko'rinmaydi (dirty read bo'lmaydi).

---

## 6. `SAVEPOINT` va `ROLLBACK TO` (savepointsiz va savepoint bilan)

### 6.1. Savepointsiz variant (butun tranzaksiya bekor bo'ladi)

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN;` | |
| `UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';`<br>`-- UPDATE 1` *(Aziz: 500 -> 700)* | |
| `UPDATE hisoblar SET balans = -50.00 WHERE egasi = 'Aziz';`<br>`ERROR:  new row for relation "hisoblar" violates check constraint "hisoblar_balans_check"` | |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Aziz';`<br>`ERROR:  current transaction is aborted, commands ignored until end of transaction block` | |
| `ROLLBACK;` | |
| `SELECT egasi, balans FROM hisoblar WHERE egasi = 'Aziz';`<br>`-- Natija: Aziz \| 500.00` *(birinchi o'zgarish ham yo'qoldi)* | |

### 6.2. `SAVEPOINT` + `ROLLBACK TO` variant (birinchi o'zgarish saqlanadi)

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN;` | |
| `UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';`<br>`-- UPDATE 1` *(Aziz: 500 -> 700)* | |
| `SAVEPOINT sp_balans;` | |
| `UPDATE hisoblar SET balans = -50.00 WHERE egasi = 'Aziz';`<br>`ERROR:  new row for relation "hisoblar" violates check constraint "hisoblar_balans_check"` | |
| `ROLLBACK TO SAVEPOINT sp_balans;` | |
| `RELEASE SAVEPOINT sp_balans;` | |
| `COMMIT;` | |
| `SELECT egasi, balans FROM hisoblar ORDER BY id;`<br>`-- Ali: 1350.00, Vali: 800.00, Dilnoza: 1200.00, Aziz: 700.00, Jasur: 900.00, Kamola: 950.00` | |

---

## 7. Qayta urinish (`retry`) mantiqining psevdokodi

```text
FUNKSIYA bajar_tranzaksiya_qayta_urinish_bilan(ish_funksiyasi, max_urinish = 5, baza_kutish_ms = 50):
    urinish = 0
    TSIKL:
        urinish = urinish + 1
        URINISH:
            natija = ish_funksiyasi()   # ichida BEGIN ... COMMIT bajariladi
            QAYTARISH natija
        XATO USHLASH db_xato:
            # 40001 = serialization_failure, 40P01 = deadlock_detected
            AGAR db_xato.sqlstate IN ('40001', '40P01') VA urinish < max_urinish:
                kutish_ms = baza_kutish_ms * (2 ** (urinish - 1)) + tasodifiy_jitter(0, 25)
                UXLASH(kutish_ms)
                DAVOM_ETISH
            AKS_HOLDA:
                XATONI_QAYTA_OTKAZISH(db_xato)
```

---

## 8. `xmin`, `xmax` va `ctid` orqali `UPDATE` dan keyin yangi versiya yozilishi

PostgreSQL da `UPDATE` qatorni joyida o'zgartirmaydi — eski tuple'ning `xmax` maydoniga joriy tranzaksiya ID si yoziladi va **yangi versiya (`ctid` va `xmin` o'zgargan holda)** qo'shiladi:

| A sessiyasi (`psql` #1) | B sessiyasi (`psql` #2) |
| :--- | :--- |
| `BEGIN;` | |
| `SELECT xmin, xmax, ctid, egasi, balans FROM hisoblar WHERE egasi = 'Vali';`<br>`-- Masalan: xmin=741, xmax=0, ctid=(0,2), egasi='Vali', balans=800.00` | |
| `UPDATE hisoblar SET balans = balans + 50.00 WHERE egasi = 'Vali';`<br>`-- UPDATE 1` | |
| `SELECT xmin, xmax, ctid, egasi, balans FROM hisoblar WHERE egasi = 'Vali';`<br>`-- Yangi versiya: xmin=742, xmax=0, ctid=(0,5), egasi='Vali', balans=850.00` | |
| `COMMIT;` | |

---

## 9. Boshidan oxirigacha bajariladigan `.sql` skript (DDL + test + `SAVEPOINT` tekshiruvi)

```sql
-- Boshidan oxirigacha xatosiz bajariladigan to'liq SQL skript
DROP TABLE IF EXISTS hisoblar;

CREATE TABLE hisoblar (
    id     SERIAL PRIMARY KEY,
    egasi  VARCHAR(100)   NOT NULL UNIQUE,
    balans NUMERIC(12, 2) NOT NULL CHECK (balans >= 0)
);

INSERT INTO hisoblar (egasi, balans) VALUES
    ('Ali',     1350.00),
    ('Vali',     800.00),
    ('Dilnoza', 1200.00),
    ('Aziz',     500.00);

-- SAVEPOINT orqali CHECK buzilishini xavfsiz qaytarish namunasi
BEGIN;
UPDATE hisoblar SET balans = balans + 200.00 WHERE egasi = 'Aziz';
SAVEPOINT sp_tekshiruv;
-- Quyidagi buyruq CHECK (balans >= 0) ni buzadigan bo'lsa, ROLLBACK TO orqali qaytariladi:
-- UPDATE hisoblar SET balans = -10.00 WHERE egasi = 'Aziz';
ROLLBACK TO SAVEPOINT sp_tekshiruv;
RELEASE SAVEPOINT sp_tekshiruv;
COMMIT;

SELECT id, egasi, balans
FROM hisoblar
ORDER BY id;
```
Muhim aniqlik: Ushbu ishchi muhitda PostgreSQL serveri (psql) o'rnatilmagani sababli sessiya jurnallari, xato matnlari (SQLSTATE 40001, current transaction is aborted), SAVEPOINT ssenariylari, xmin/xmax/ctid versiyalanish misollari, qayta urinish (retry) psevdokodi va .sql skript PostgreSQL semantikasiga muvofiq tayyorlandi; ularni haqiqiy psql oynalarida ishga tushirib, chiqishlarni bevosita tekshirishingiz kerak.

1. Izolyatsiya darajalari, snapshot va anomaliyalar
READ COMMITTED da Non-Repeatable Read: B sessiyasi o'zgartirib COMMIT qilganidan so'ng A sessiyasining ikkinchi SELECT so'rovi yangi qiymatni ko'rsatadi.

REPEATABLE READ da eski qiymat va SQLSTATE 40001: REPEATABLE READ da snapshot tranzaksiya ichidagi birinchi ma'lumot o'qish (SELECT) so'rovida muzlaydi, shu bois ikkinchi SELECT eski qiymatni qaytaradi; A sessiyasi B tomonidan o'zgartirilgan o'sha qatorni UPDATE qilishga uringanda esa could not serialize access due to concurrent update (SQLSTATE 40001) xatosi chiqadi.

Phantom Read: READ COMMITTED da COUNT(*) ikkinchi o'qishda B qo'shgan qator tufayli o'zgaradi; REPEATABLE READ da esa o'zgarmaydi, chunki PostgreSQL snapshot isolation mexanizmi bu yerda SQL standartidan kuchliroq ishlaydi.

READ UNCOMMITTED va MVCC: SHOW transaction_isolation read uncommitted ko'rsatsa ham dirty read sodir bo'lmaydi, chunki PostgreSQL MVCC orqali faqat commit qilingan versiyalarni ko'rsatadi.

2. SAVEPOINT, retry mantiqi va xmin/xmax/ctid
SAVEPOINT vs savepointsiz: Xatolikdan keyin SAVEPOINT ishlatilmasa, tranzaksiya abort holatiga tushib, keyingi buyruqlarga current transaction is aborted qaytaradi; ROLLBACK TO SAVEPOINT esa avvalgi muvaffaqiyatli buyruqni saqlab qoladi.

Qayta urinish (retry) psevdokodi: 40001 va 40P01 kodlarini ushlab, cheklangan urinishlar soni bilan eksponensial kutish (backoff + jitter) qo'llanadi.

xmin, xmax, ctid: UPDATE eski qatorni joyida o'zgartirmaydi, balki yangi tuple versiyasini (ctid va xmin o'zgargan holda) yozadi.
