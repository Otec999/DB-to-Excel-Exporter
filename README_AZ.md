<img src="./assets/banner.svg" width="100%" alt="DB to Excel">

[English](README_EN.md) · [Русский](README_RU.md) · **Azərbaycan**

<div align="center">

# 📊 SQL to Excel Exporter

**SQL cədvəllərini Excel-ə ixrac**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-green)
![License](https://img.shields.io/badge/License-MIT-orange)

<br>

</div>

---

## 📝 Təsvir

**SQL to Excel Exporter** SQL verilənlər bazasına qoşulan, cədvəl siyahısını yükləyən və onları Excel (`.xlsx`) formatına ixrac edən masaüstü GUI tətbiqidir. **SQL Server**, **MySQL** və **PostgreSQL** ilə işləyir.

## ✨ İmkanlar

| Funksiya | Təsvir |
|---------|-------------|
| 🔌 **Verilənlər bazasına qoşulma** | SQL Server, MySQL, PostgreSQL — connection string vasitəsilə |
| 📋 **Cədvəl siyahısı** | Bazadakı bütün cədvəlləri avtomatik gətirir |
| 📤 **Tək ixrac** | Seçilmiş cədvəli `.xlsx` faylına ixrac edir |
| 📦 **Kütləvi ixrac** | Bütün cədvəlləri ayrı-ayrı Excel fayllarına ixrac edir |
| ⚙️ **Parametrlər** | Sətir indeksini daxil etmək, ixracdan sonra faylı avtomatik açmaq |
| 📜 **Əməliyyat jurnalı** | Vaxt damğaları ilə ətraflı jurnal |
| 🎨 **GUI** | Səliqəli PyQt6 interfeysi |

## 🚀 Quraşdırma və işə salma

```bash
# Clone
git clone https://github.com/Otec999/DB-to-Excel-Exporter.git
cd DB-to-Excel-Exporter

# Install dependencies
pip install -r requirements.txt

# Run
python main.py
```

## 🔌 Qoşulma nümunələri

| Verilənlər bazası | Connection String |
|----|-------------------|
| **SQL Server** | `mssql+pyodbc://server/db?trusted_connection=yes&driver=ODBC+Driver+17+for+SQL+Server` |
| **MySQL** | `mysql+pymysql://root:password@localhost/your_database` |
| **PostgreSQL** | `postgresql://postgres:password@localhost:5432/your_database` |

> **💡 Məsləhət:** Tətbiqdə populyar verilənlər bazaları üçün hazır şablon düymələri var.

## 📸 Necə istifadə etməli

1. **Connection string** daxil edin (və ya şablon düyməsinə basın)
2. **"Connect & Load Tables"** düyməsinə basın — bütün cədvəllər yüklənəcək
3. Açılan siyahıdan cədvəl seçin
4. **"Export Selected Table"** düyməsinə basın və saxlama yerini seçin
5. Və ya hamısını bir dəfəyə ixrac etmək üçün **"Export ALL Tables"** düyməsinə basın

## 📦 Asılılıqlar

```
PyQt6     — graphical user interface
pandas    — data manipulation
openpyxl  — Excel file creation
sqlalchemy — database connection
pyodbc    — SQL Server driver
```

---

<div align="center">

## 👨‍💻 Müəllif

**Otec999**

[![GitHub](https://img.shields.io/badge/GitHub-Otec999-181717?logo=github)](https://github.com/Otec999)

---

⭐ **Layihə xoşunuza gəlirsə, ulduz qoyun!** ⭐

</div>
