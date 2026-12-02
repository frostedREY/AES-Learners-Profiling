# 🎓 AES Learners Profiling System

> Know every learner. Support every learner.

A privacy-first, offline-capable learner profiling platform designed for Philippine public elementary school teachers.

AES Learners Profiling System helps teachers transform School Form 1 (SF1) data into meaningful learner profiles by combining academic performance, home learning support, intervention needs, and risk indicators into a single organized platform.

Built specifically for **Kinder to Grade 6**, the system assists teachers in identifying learners who require additional support while maintaining compliance with data privacy principles through local-only data storage.

---

## 🚧 Current Status

**Beta Version 1.17**

This project is currently under active testing and development.

Features and workflows may change as feedback from teachers and school administrators is incorporated.

---

## ✨ Key Features

### 📥 SF1 Auto-Import

Import school records directly from:

- LIS-exported SF1 (.xls)
- LIS-exported SF1 (.xlsx)

Automatically extracts:

- LRN
- Learner Name
- Sex
- Date of Birth
- Age
- Mother Tongue
- Religion
- Address
- Guardian Information
- School Context

---

### 👥 Comprehensive Learner Profiling

Track learner information beyond basic demographics:

#### Academic Profile

- Reading Level
- Writing Level
- Numeracy Level

Assessment Categories:

- Independent
- Instructional
- Frustration
- Non-Reader / Non-Writer
- Non-Numerate
- Not Yet Assessed

---

### 🏠 Home Learning Support Assessment

Capture learner support context including:

- Guardian literacy
- Guardian availability
- Parental responsiveness
- Home learning environment
- Languages spoken at home

This information helps teachers determine whether home-based interventions are realistic and effective.

---

### 📊 Automatic Home-Support Categorization

The system automatically recommends learner support categories:

| Category | Description |
|-----------|------------|
| A | Home can reinforce learning |
| B | Partial home support |
| C | Low home support |
| D | Needs follow-up |

Teachers may override the recommendation when necessary.

---

### ⚠️ Learner Risk Monitoring

Track vulnerable learners using teacher-observed risk indicators:

- Frequent Absences
- Failing Grades
- Behavioral Concerns
- Health/Nutrition Issues
- Family or Financial Difficulties
- Child Protection Concerns
- Solo Parent Household
- Orphaned / Guardian Only Care
- Working Student
- Custom Risk Factors

---

### 🎯 Program Tagging

Track beneficiaries of major interventions:

- ARAL Program
- SBFP
- LARDO
- PWD
- Indigenous Peoples (IP)

Additional details such as disability type and tribal affiliation can also be recorded.

---

### 🖨 Printable Learner Profiling Sheets

Generate professional DepEd-style learner profile sheets containing:

- School Information
- Learner Identity
- Academic Levels
- Home Learning Support Profile
- Program Membership
- Risk Flags
- Teacher Observations

Suitable for:

- Parent Conferences
- Learner Case Management
- School Records
- Intervention Planning

---

### 🔒 Privacy-First Design

Unlike cloud-based systems:

✅ No server required

✅ No internet required

✅ No learner information uploaded

✅ All records remain on the teacher's device

✅ Local PIN protection included

---

### 💾 Backup and Restore

Safeguard learner records through:

- JSON backup export
- Local restoration
- Record merging through LRN matching
- Protection against accidental data loss

---

### 📱 Offline-First Architecture

Designed for schools with limited connectivity.

Runs entirely inside the browser using:

- HTML5
- CSS3
- Vanilla JavaScript
- IndexedDB
- LocalStorage

No installation required.

---

## 🎓 Intended Users

This project is designed for:

- Classroom Advisers
- Elementary Teachers
- Reading Coordinators
- ARAL Implementers
- School Heads
- Learner Support Teams
- School-Based Management Teams

---

## 🛠 Technology Stack

- HTML5
- CSS3
- JavaScript (Vanilla)
- IndexedDB
- LocalStorage
- SheetJS (XLSX)

---

## 🔐 Data Privacy

AES Learners Profiling System follows a privacy-first approach.

All learner records remain stored locally on the teacher's device and are never transmitted to external servers.

Teachers remain responsible for handling learner information in accordance with:

**Republic Act No. 10173**
(Data Privacy Act of 2012)

---

## 🚀 Installation

1. Download or clone the repository

```bash
git clone https://github.com/frostedREY/AES-Learners-Profiling.git
```

2. Download SheetJS

```text
xlsx.full.min.js
```

3. Place the file inside the same folder as:

```text
index.html
```

4. Open

```text
index.html
```

using any modern browser.

---

## 🧭 Roadmap

Planned future features:

- Dashboard Analytics
- Intervention Tracking
- Parent Conference Logs
- Reading Assessment History
- Numeracy Assessment History
- Multi-Class Support
- School-Wide Reporting
- Progress Monitoring
- Enhanced Security Features

---

## 🤝 Contributing

Suggestions, bug reports, and feature requests are welcome.

If you are a teacher, school head, or education stakeholder interested in improving the project, feel free to open an issue or submit feedback.

---

## 📜 License

MIT License

You are free to use, modify, and distribute this software provided proper attribution to the original author is maintained.

---

## 👨‍💻 Author

**Rey Apas**

Teacher I | Department of Education Philippines

🌐 GitHub  
https://github.com/frostedREY

📝 Portfolio  
https://eduvibeswithrey.blogspot.com/p/my-learning-journey.html

---

## 💖 Support the Project

If this project helped your school, saved you time, or improved learner monitoring, consider supporting future development.

Every contribution helps sustain the creation of free educational tools for teachers and schools.

---

## ⭐ Acknowledgement

If you use this project in your school, district, division, research, or educational initiative, attribution to the original author is highly appreciated.

Developed with ❤️ by **Rey Apas**
