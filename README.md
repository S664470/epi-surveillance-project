# epi-surveillance-project

End-to-end weekly epidemiological surveillance pipeline covering field data collection, automated QA cleaning, relational SQL modeling, and Power BI reporting.

## Overview | نظرة عامة
مشروع متكامل لإدارة بيانات **الترصد الوبائي الأسبوعي (Weekly Epidemiological Surveillance)** يغطي الدورة الكاملة من الإدخال الميداني وحتى لوحات المتابعة واتخاذ القرار:

1. **جمع البيانات (KoboToolbox / XLSForm):** استمارة تدعم البلاغ الصفري (`zero_reporting`) ومجموعة تكرار (`repeat`) لبيانات الحالات مع توليد معرّف حالة (`case_id`).
2. **التنظيف والتدقيق (Python / pandas):** فصل أوراق التصدير (المواقع والحالات وربطها عبر `_index` / `_parent_index`)، حساب الأسبوع الوبائي (`epi_week`)، كشف التكرارات والقيم الشاذة، وإخراج ملفات Excel منظمة مع سجل أخطاء (`QA Log`).
3. **النمذجة والاستعلام (SQL):** بناء جداول علائقية (المواقع، الإرسالات، الحالات، وتقويم الأسابيع الوبائية) واستعلامات لمؤشرات الاتجاه، الإكمال، ومعدلات التكرار.
4. **التصور واتخاذ القرار (Power BI):** لوحة متابعة تفاعلية تعرض الحالات حسب الأسبوع الوبائي، توزيع المرافق، نسبة البلاغ الصفري، وحالة جودة البيانات.

## Repository Structure | هيكلة المشروع
```text
epi-surveillance-project/
├── forms/          # KoboToolbox XLSForm definitions
├── data/
│   └── mock/       # Synthetic test datasets (no PII)
├── scripts/        # Python cleaning, merging, and QA scripts
├── sql/            # Schema definitions and analytical queries
├── dashboards/     # Power BI (.pbix) files and screenshots
└── README.md
