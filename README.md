# VaultQR — Personal Identity & Access-Controlled QR Hub

Store your frequently used personal information, family details, marksheets, Aadhaar/government IDs, and custom details in structured sections—and share them through one smart QR code with granular access control.

## Key Features

- **Structured Data Sections**:
  - **Personal Identity**: Name, Date of Birth, Age (auto-calculated from DOB), Gender, Blood Group, Mobile, Email, Address, and Profile Photo.
  - **Family Details**: Father's Name & Contact, Mother's Name & Contact, Emergency Contact.
  - **Marksheets & Academics**: Qualification, Institution, Roll No, CGPA/Percentage, plus uploadable Marksheet entries (PDF/PNG/JPG).
  - **Aadhaar & Government IDs**: Aadhaar, PAN, Passport, Driving License/Voter ID, plus ID scan attachments.
  - **Other Important Details**: Custom fields and additional documents.
- **Per-Item Visibility (`Public` vs `Restricted`)**:
  - Public fields appear to anyone who scans the QR code.
  - Restricted items (like Aadhaar, Marksheets, and Family details) are stripped on the server and remain hidden unless the scanner provides a valid **Access Key**.
- **Authorized People & Access Passes**:
  - Create named Access Passes for specific people/organizations (e.g., College Admission, HR Verification) with custom or auto-generated 6-character keys, section-level permissions, optional expiration, personal unlock links/QRs, instant revoke, and scan activity logs.
- **QR Studio & Live Scan Simulator**:
  - Generate customizable QR codes, download high-res PNGs, print ID cards, switch to your Wi-Fi/LAN IP for mobile camera scanning, and simulate Public vs. Authorized views side by side.

## Running Locally

```bash
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- API Server: `http://localhost:3001`

For production mode (single server serving built assets):

```bash
npm run build
npm start
```
