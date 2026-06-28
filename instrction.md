Use this prompt in Trae AI:

---

# Project: Professional Resume Website for Zainab Yaseen

Create a modern, responsive, professional portfolio/resume website using only HTML, CSS, and JavaScript.

## Requirements

### Folder Structure

```text
project-root/
│
├── index.html
├── resume.html
│
└── assets/
    ├── css/
    │   └── app.css
    │
    ├── images/
    │   ├── profile.jpg
    │   ├── hero-bg.jpg
    │   └── icons/
    │
    └── other/
```

---

## Design Requirements

Create a clean, modern, elegant, and professional UI.

Style inspiration:

* Modern healthcare professional website
* Minimalist design
* Soft shadows
* Professional typography
* Mobile-first responsive design
* White background with subtle accent colors
* Smooth animations
* Modern cards
* Professional spacing system
* Accessibility friendly

Color palette:

```css
Primary: #2563EB
Secondary: #0EA5E9
Success: #10B981
Background: #F8FAFC
Text: #1E293B
Muted Text: #64748B
Border: #E2E8F0
```

Typography:

* Inter
* Poppins
* System fallback fonts

---

# Pages

## 1. index.html

Professional landing page.

Sections:

### Hero Section

Name:

Zainab Yaseen

Title:

Psychologist | Behaviour Therapist | Autism Specialist

Short Introduction:

Dedicated psychology professional with experience in autism support, behavioural therapy, ADHD intervention, inclusive education, and developmental disabilities.

Buttons:

* View Resume
* Download CV

Professional profile image placeholder.

---

### About Section

Professional summary based on experience and education.

---

### Skills Section

Display skills in modern cards/tags.

Skills include:

* ADHD Intervention
* Autism Spectrum Support
* Behaviour Therapy
* Behaviour Management
* IEP Development
* Inclusive Education
* Down Syndrome Support
* Intellectual Disabilities
* Developmental Disabilities
* Evidence-Based Therapy
* Non-Verbal Literacy Support
* Concrete Language Development
* Emotional Regulation
* Child Development
* Classroom Support
* Shadow Teaching
* Communication Skills
* Case Reporting
* Data Documentation
* Healthcare Compliance

---

### Experience Section

Timeline design.

#### Coordinator

Children Library Complex
Lawrence Road Lahore

Duration:
3 Months

#### Behaviour Therapist

Noor Zainab Rehabilitation Center
Iqbal Town Lahore

Duration:
1 Year

#### Internship

Medlane Complex
Kalma Chowk Lahore

Duration:
Internship Experience

#### Shadow Teacher

Beaconhouse School
Walton Road Lahore

Duration:
1 Year

---

### Education Section

#### BS Psychology

Government College University Faisalabad

#### Specialization in Autism

University of Education Lahore

#### Intermediate (ICS Science)

Government Degree College

#### Matriculation (Science)

BISE Lahore

---

### Languages

* Urdu
* English

---

### Hobbies

* Book Reading
* Internet Surfing

---

### Contact Section

Location:
Lahore, Pakistan

Phone:
0302-1148115

Professional contact card design.

---

## 2. resume.html

Create an ATS-friendly printable resume.

Requirements:

* Single-page professional CV layout
* Optimized for A4 paper
* Clean typography
* ATS compliant
* Professional header
* Skills section
* Experience section
* Education section
* Contact information
* Languages
* Hobbies

---

# Print Functionality

IMPORTANT:

When the user clicks:

```html
Download CV
```

or

```html
Print Resume
```

The browser should automatically open:

```javascript
window.print();
```

Additionally:

### Print CSS

Create proper print media queries.

Requirements:

```css
@media print {
  /* Hide navigation */
  /* Hide unnecessary UI */
  /* Optimize margins */
  /* A4 sizing */
  /* Black text */
  /* Preserve formatting */
}
```

The resume page must print perfectly on A4 paper and allow:

* Save as PDF
* Print
* Download PDF through browser print dialog

The print dialog should automatically open when:

```html
resume.html?print=true
```

Example:

```javascript
const params = new URLSearchParams(window.location.search);

if (params.get('print') === 'true') {
    window.onload = () => {
        window.print();
    };
}
```

---

## Technical Requirements

* Pure HTML5
* Pure CSS3
* Vanilla JavaScript
* No frameworks
* SEO friendly
* Responsive
* Mobile, Tablet, Desktop support
* Semantic HTML
* Accessibility support
* Clean folder structure
* Well-commented code
* Reusable CSS variables
* Modern CSS Grid and Flexbox
* Smooth scrolling
* Hover animations
* Print optimized

---

## Deliverables

Generate:

1. Complete `index.html`
2. Complete `resume.html`
3. Complete `assets/css/app.css`
4. Responsive layout
5. Print functionality
6. Download CV button
7. Professional modern UI
8. ATS-friendly printable resume
9. Proper file structure exactly as specified
10. Production-ready code with no placeholders except profile image

The final result should look like a premium professional psychologist/behaviour therapist portfolio suitable for employers, clinics, rehabilitation centers, schools, and special education institutions.
