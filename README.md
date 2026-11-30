# Fabrics Repair Team - Money Receipt Voucher Studio & 4-in-1 A4 Sheet

This project contains the pixel-perfect, high-fidelity implementation of the **3 Money Receipt styles** with your exact company information and updated field text from your reference design.

- **Company Name**: `FABRICS REPAIR TEAM`
- **Location**: `House: 15, Road: 15, Block: C, Section: 10, Mirpur, Dhaka-1216.`
- **Mobile Number**: `01858-153659`

---

## 🎨 Exact Style 1 Layout (Updated to match photo)

### 1. Style 1: Fabrics Repair Team (Faiza Look - Orange Badge & Bottom Banner)
- **Framing**: Rich dark brown outer border framing the voucher.
- **Header**: Light grey top band with bold amber-orange `FABRICS REPAIR TEAM`, medium grey separator bar, and `Money Receipt` badge with golden curved ribbon.
- **Form Fields (Authentic Italic Serif & Dotted Lines)**:
  - `Receipt No.` [ dotted line ] `Date:` [ ][ ][ ][ ][ ][ ] (6 individual boxed cells)
  - `Received from` [ dotted line spanning full width ]
  - `Amount in words` [ dotted line spanning full width ]
  - `Payment method / Cheque No.` [ dotted line ]  `Bank` [ dotted line ]
  - `Payment date` [ dotted line ]  `Purpose` [ dotted line ]
  - `TK.` [ rounded grey box ]  `...................................` `Authorized Signature`
- **Footer Bar**:
  - Yellow section with location icon: `House: 15, Road: 15, Block: C, Section: 10, Mirpur, Dhaka-1216.`
  - Grey section with phone icon: `01858-153659`.

---

## 📄 New Feature: 4 Vouchers on 1 Page (A4 Sheet Generator)

Access page at:
```
http://localhost:3000/sheet.html
```
or open:
```
d:\arifmama\sheet.html
```

### Key Logic & Features in `sheet.html`:
1. **Dynamic Style Selector**:
   - Select **Style 1** (Faiza Look - Orange/Yellow) -> generates 4 copies of Style 1 on the A4 page!
   - Select **Style 2** (Modern Silver / Grey) -> generates 4 copies of Style 2!
   - Select **Style 3** (Warm Gold / Ochre) -> generates 4 copies of Style 3!
2. **Auto-Numbering (Sequential Serial Numbers)**:
   - Enter starting number (e.g. `0841`), and slips automatically number `0841`, `0842`, `0843`, `0844`!
3. **Date Synchronizer**:
   - Set the date once at the top to automatically sync across all 4 vouchers.
4. **Data Sync ("Sync Slip 1 to All")**:
   - Click one button to copy client name, amount, bank, and purpose from Slip 1 to Slips 2, 3, and 4!
5. **Blank Pads Mode**:
   - Clear all 4 slips with one click to print empty voucher pad sheets for handwriting.
6. **Perforation / Cut Guidelines**:
   - Each voucher is separated by a dashed cut guideline (`✂ Cut Here`) matching commercial print shop standards.
7. **Direct PDF Download**:
   - One-click **"Download PDF (4 on 1 Page)"** button downloads an authentic A4 portrait PDF file `Fabrics_Repair_Team_4_Voucher_Sheet_S1.pdf`.
8. **Print A4 Sheet**:
   - One-click **"Print A4 Sheet"** with `@page { size: A4 portrait; margin: 4mm 6mm; }`.

---

## 💻 Available Pages

1. **[index.html](file:///d:/arifmama/index.html)** — Single Voucher Studio
   - Contains all 3 distinct voucher styles.
   - Individual "Download PDF" & "Print" buttons for each receipt.
   - Master "Download PDF" (all 3) & "Print All" buttons.
   - Link to 4-in-1 A4 Sheet.

2. **[sheet.html](file:///d:/arifmama/sheet.html)** — 4-in-1 A4 Sheet Generator
   - Renders 4 vouchers on a single A4 page with cutting guides.
   - Switch between Style 1, Style 2, and Style 3.
   - Auto-numbering and direct A4 PDF download.

---

## 🚀 How to Run Locally

Start server (if needed):
```powershell
node server.js
```
Then visit:
- Studio: `http://localhost:3000/index.html`
- 4-in-1 A4 Sheet: `http://localhost:3000/sheet.html`
