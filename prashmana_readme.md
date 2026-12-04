# PrashMana — Classical Chyavanprash Calculator

**Where Classical Mana Meets Modern Precision**

**PrashMana** is a zero-dependency, mobile-responsive web application designed for **Rasashastra & Bhaishajya Kalpana (RSBK)** academic practicals, BAMS students, researchers, and authentic Ayurvedic pharmacies. It standardizes classical Chyavanprash batch calculations across varying fresh *Amalaki* (*Emblica officinalis*) fruit sizes while preserving strict adherence to classical Samhita proportions.

---

## Classical Foundations

PrashMana implements the authentic *Mana-Paribhasha* and formulation standards from:
- **Sharangadhara Samhita** (*Madhyama Khanda*, Chapter 8 — *Avaleha Kalpana*): 12 *Pala Go-Ghrita* (without *Tila Taila*), complete 36 *Kwatha Dravyas*, and the *Ardra-Dviguna* (fresh drug doubling) rule with the 4 classical *Nitya-Ardra* exceptions (*Guduchi, Vasa, Shatavari, Ashwagandha*).
- **Charaka Samhita** (*Chikitsa Sthana*, Chapter 1/1 — *Rasayana Adhyaya*): 6 *Pala Go-Ghrita* + 6 *Pala Tila Taila* Sneha ratio.
- **Bhavaprakasha Nighantu**: Standardized *Pratinidhi Dravyas* (classical substitutes) for *Ashtavarga* ingredients.

---

## Key Features

- **Dual Samhita Switch:** Instant switching between *Sharangadhara Samhita* and *Charaka Samhita* standards, with automatic row cleanup (e.g., *Tila Taila* auto-hides in Sharangadhara mode).
- **Forward & Reverse Calculation Modes:**
  - **By Amalaki Weight (kg):** Compute exact batch ingredients from available fresh *Amalaki*.
  - **By Target Yield (kg):** Enter the desired finished Chyavanprash weight (e.g., 50 kg) to auto-calculate required fresh *Amalaki* and all accompanying dravyas.
- **Any-Size Fruit Adaptation & Silent Shelf-Life Protection:** Includes a quick 10-fruit weighing helper. Automatically safeguards *Sharkara* and *Sneha* concentrations when extra-large hybrid fruits are used, preventing spoilage and fungal growth.
- **All 36 Classical Kwatha Dravyas:** Interactive **Dry / Fresh** toggle for every herb with automatic *Ardra* doubling and *Nitya-Ardra* lockouts.
- **Trilingual Interface:** Seamless switching between **English**, **हिन्दी (Hindi)**, and **ગુજરાતી (Gujarati)** across the entire UI, drug tables, printouts, and WhatsApp exports.
- **Lab-Ready Weighing Checklist & Composition Bar:** Live tap-to-tick weighing progress tracker paired with a visual batch composition balance strip.
- **Optional Cost Estimator (₹):** Toggleable raw-material costing module (default hidden) with editable local market rates (₹/kg) for total batch cost, per-kg cost, and per-500 g jar cost.
- **Compact 2-Page BMR Print / PDF & WhatsApp Share:** Generates a clean, print-ready A4 Batch Manufacturing Record (with Batch No., Date, Prepared By fields, and a 2-column 36-drug checklist) and supports 1-click formatted WhatsApp sharing.

---

## How to Run or Deploy

PrashMana is built as a **single self-contained HTML file** (`index.html`) with zero external frameworks or build steps required.

### Run Locally
1. Download or clone this repository.
2. Double-click `index.html` to open it in any modern web browser (mobile or desktop).

### Deploy Free on Netlify
1. Rename the latest HTML file to `index.html` inside a dedicated folder.
2. Visit [app.netlify.com/drop](https://app.netlify.com/drop) and drag-and-drop the folder.
3. Update `APP_CONFIG` inside `index.html` with your Feedback Form URL, Contact link, and Zenodo DOI.

---

## How to Cite

If you use **PrashMana** in academic teaching, RSBK practicals, institutional SOPs, or research publications, please cite it as:

> Mundadiya, Y. D. (2026). *PrashMana: Classical Chyavanprash Proportion Calculator* (Version 1.0) [Web Application]. Department of Rasashastra & Bhaishajya Kalpana (RSBK), Ayurveda.

*(Once archived on Zenodo, append the permanent DOI URL to this citation.)*

---

## Author & Contact

**Dr. Yagnik D. Mundadiya**  
Department of Rasashastra & Bhaishajya Kalpana (RSBK), Ayurveda  

For custom Ayurvedic SOPs, standardized pharmacy batch sheets, or RSBK academic collaborations, please reach out via the contact link provided in the application.

---

## License

This project is released for academic, educational, and authentic Ayurvedic pharmacy use. Attribution to the author is required for all distributions, adaptations, and institutional adoptions.