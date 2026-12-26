# داشبورد مانیتورینگ شبکه و SD-WAN فایروال FortiGate در گرافانا و زبیکس

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Zabbix](https://img.shields.io/badge/Zabbix-6.4%20%7C%207.x%20%7C%208.0-red.svg)](https://www.zabbix.com/)
[![Grafana](https://img.shields.io/badge/Grafana-10.x%20%7C%2011.x%20%7C%2012.x%20%7C%2013.x-orange.svg)](https://grafana.com/)

> 🇬🇧 **English Documentation:** [README.md](./README.md)

یک داشبورد **کاملاً خودکار (Auto-Discovery)** و آماده محیط پروداکشن برای مانیتورینگ **اینترفیس‌های شبکه و وضعیت Performance SLA در SD-WAN فایروال‌های FortiGate** در گرافانا، که **۱۰۰٪ مبتنی بر تمپلیت رسمی زبیکس (`FortiGate by SNMP`)** است — بدون نیاز به حتی یک آیتم کاستوم، اسکریپت اضافه یا هاردکد کردن نام فایروال و اینترفیس‌ها.

---

## پیش‌نمایش داشبورد

![پیش‌نمایش داشبورد مانیتورینگ فایروال FortiGate](./docs/images/dashboard-preview.jpg)

---

## ویژگی‌های کلیدی

- **۱۰۰٪ سازگار با تمپلیت رسمی زبیکس**: تمام ۷ آیتم مورد استفاده در این داشبورد به صورت پیش‌فرض در تمپلیت رسمی `FortiGate by SNMP` وجود دارند و هیچ تغییری در زبیکس لازم نیست.
- **کشف خودکار کامل (Full Auto-Discovery)**: پس از ایمپورت، متغیرهای بالای داشبورد (`Host Group`، `Firewall Host`، `Interface / WAN Link` و `SD-WAN SLA`) به صورت خودکار از زبیکس خوانده می‌شوند.
- **تحلیل چندلایه پایداری لینک (Multi-Layer Availability Timeline)**: نمایش هم‌زمان وضعیت فیزیکی پورت (**Physical Port**) در کنار وضعیت سلامت (**SD-WAN Health**) برای تفکیک سریع قطعی لینک فیزیکی از اختلال در سمت ISP یا روتینگ.
- **مانیتورینگ دقیق ترافیک و پهنای باند**: نمایش حجم کل دانلود، آپلود، ترافیک مجموع، سرعت لینک، وضعیت پورت و نمودار لحظه‌ای پهنای باند.
- **شاخص‌های کیفیت SD-WAN SLA**: گیج درصد آپتایم SLA، میانگین Packet Loss، کارت وضعیت سلامت (`SD-WAN OK` / `SD-WAN DOWN`) و نمودار هم‌زمان **Packet Loss & Jitter**.
- **سازگار با Zabbix 7.x / 8.0 و Grafana 12 / 13**: تنظیم خودکار `useTrends: "false"` برای جلوگیری از خطاهای تاریخچه در پلاگین زبیکس گرافانا.

---

## پنل‌های داشبورد (۱۱ پنل)

1. **ردیف اول (KPIهای اینترفیس):** `Total Download`، `Total Upload`، `Total Traffic`، `Link Speed`، `Port Status`
2. **ردیف دوم (شاخص‌های SD-WAN):** `SD-WAN SLA (%)`، `SD-WAN SLA Avg Packet Loss`، `SD-WAN SLA Status`
3. **ردیف سوم:** `Multi-Layer Availability Timeline: Physical Port vs SD-WAN`
4. **ردیف چهارم:** `SD-WAN SLA - Packet Loss & Jitter`
5. **ردیف پنجم:** `Real-Time Bandwidth Usage`

---

## پیش‌نیازها

1. **Zabbix Server** (نسخه `6.4`، `7.x` یا `8.0`) با تمپلیت رسمی **`FortiGate by SNMP`** روی فایروال(ها).
2. فعال بودن **SD-WAN Performance SLA** روی فایروال FortiGate (پنل‌های ترافیک و پورت فیزیکی حتی بدون SD-WAN نیز کار می‌کنند).
3. **Grafana** (نسخه `10.x` تا `13.x`) به همراه پلاگین رسمی **`alexanderzobnin-zabbix-app`**.

---

## نحوه نصب و ایمپورت (در کمتر از ۱ دقیقه)

1. فایل [`grafana/fortigate-sdwan-network-monitoring.json`](./grafana/fortigate-sdwan-network-monitoring.json) را دانلود کنید.
2. در گرافانا به مسیر **Dashboards → New → Import** بروید.
3. فایل JSON را آپلود کنید.
4. در زمان ایمپورت، دیتاسورس **Zabbix** خود را انتخاب کرده و روی **Import** کلیک کنید.
5. از منوهای بالای داشبورد، گروه، فایروال، اینترفیس و SLA دلخواه خود را انتخاب کنید.

---

## لایسنس و سازنده

منتشر شده تحت لایسنس **MIT** ([LICENSE](./LICENSE)).

**سازنده:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
