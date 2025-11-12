# OncoEcon Platform Design Guidelines

## Design Approach

**Selected Framework: Healthcare-Optimized Material Design**

Rationale: This is a utility-focused healthcare platform requiring clinical professionalism, accessibility compliance, and information clarity. Material Design provides the structured hierarchy, form patterns, and data visualization components essential for medical decision-support tools while maintaining trust and usability across diverse user literacy levels.

---

## Core Design Principles

1. **Clinical Trust**: Professional, calm aesthetics that inspire confidence in medical and financial recommendations
2. **Compassionate Clarity**: Empathetic design that acknowledges patient stress while providing clear, actionable information
3. **Accessible First**: WCAG 2.1 AA compliance with consideration for low-literacy users and low-bandwidth environments
4. **Role-Adaptive**: Distinct visual hierarchies for patient, clinician, navigator, and admin experiences

---

## Color Palette

### Light Mode (Primary)
- **Primary Brand**: 210 85% 45% (Medical Blue - trust, calm, clinical)
- **Secondary/Accent**: 150 65% 50% (Healthcare Green - growth, hope, positive outcomes)
- **Error/Alert**: 0 75% 55% (Clinical Red - critical information)
- **Warning**: 35 90% 55% (Amber - caution, review needed)
- **Success**: 145 70% 45% (Confirmation Green)
- **Neutral Base**: 220 15% 96% (backgrounds)
- **Text Primary**: 220 20% 15%
- **Text Secondary**: 220 15% 45%

### Dark Mode (Optional Secondary)
- **Primary Brand**: 210 75% 65%
- **Background**: 220 15% 12%
- **Surface**: 220 15% 18%
- **Text Primary**: 220 10% 95%

**Rationale**: Medical blue as primary conveys trust and professionalism expected in healthcare. Green accent adds hopeful, positive reinforcement for financial planning progress. Conservative color use respects the serious healthcare context.

---

## Typography

**System**: Inter (primary), system fallbacks for performance

- **Display/Hero (H1)**: 2.5rem (40px), font-weight 700, tight line-height (1.2)
- **Page Headers (H2)**: 2rem (32px), font-weight 600
- **Section Headers (H3)**: 1.5rem (24px), font-weight 600
- **Subsections (H4)**: 1.25rem (20px), font-weight 600
- **Body Large**: 1.125rem (18px), font-weight 400, line-height 1.6 (for patient-facing content)
- **Body Regular**: 1rem (16px), font-weight 400, line-height 1.6
- **Body Small**: 0.875rem (14px), font-weight 400, line-height 1.5
- **Labels/Captions**: 0.75rem (12px), font-weight 500, uppercase letter-spacing 0.05em

**Multi-language Consideration**: Use lang-specific font stacks for Hindi (Noto Sans Devanagari) with proper fallback chains

---

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 6, 8, 12, 16, 24
- Base spacing: p-4, m-4
- Card padding: p-6
- Section spacing: py-12, py-16
- Large gaps: gap-8, gap-12
- Container max-width: max-w-7xl (admin), max-w-4xl (patient forms)

**Grid System**:
- Dashboard layouts: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Forms: single column on mobile, two-column on desktop (md:grid-cols-2)
- Data tables: responsive with horizontal scroll on mobile
- Cards: consistent 8px border-radius, subtle shadow (shadow-sm hover:shadow-md)

---

## Component Library

### Navigation
- **Top Nav (All Users)**: Fixed header with role indicator, user menu, language selector
- **Side Nav (Clinician/Admin)**: Persistent left sidebar with icon + label, collapsible on mobile
- **Patient Nav**: Simple bottom tab bar on mobile, top horizontal on desktop
- **Breadcrumbs**: Show navigation path for complex workflows

### Forms & Input
- **Text Fields**: Outlined style with floating labels, clear error states with helper text
- **Dropdowns**: Native select enhanced with icons, search for long lists
- **Radio/Checkbox**: Large touch targets (min 44px), clear visual selected states
- **File Upload**: Drag-and-drop with progress indicators, OCR feedback for medical documents
- **Date Pickers**: Calendar widget for appointment scheduling
- **Currency Input**: Rupee symbol prefix, thousand separators, supports both ₹ and $ display

### Data Display
- **Cost Breakdown Cards**: Itemized list with expandable details, color-coded by category (surgery: blue, medication: green, diagnostics: purple)
- **Progress Indicators**: Linear progress for treatment timeline, circular for completion percentage
- **Comparison Tables**: Side-by-side hospital rate comparison with highlight on best value
- **Financial Dashboard**: Large KPI cards with trend indicators (↑↓), mini sparkline charts
- **Eligibility Checker Results**: Clear yes/no with required documents checklist

### Clinical Components
- **Treatment Protocols**: Step-by-step accordion with expand/collapse, clinician notes section
- **Prediction Results**: Confidence interval visualization, SHAP explainability shown as horizontal bar chart of top 3 drivers
- **Disclaimer Banners**: Prominent warning about decision-support nature (not prescriptive), requires clinician review
- **Override Modal**: Clinician signature/approval workflow with reason field and audit trail reference

### Admin/Analytics
- **KPI Dashboard**: 2x2 or 3x3 grid of metric cards with period comparison
- **Audit Logs**: Filterable data table with timestamp, user, action columns, export functionality
- **Patient Pipeline**: Kanban-style status board (registered → predicted → planned → approved)

### Feedback & Status
- **Notifications**: Toast for success/info, persistent banner for warnings, modal for critical actions
- **Loading States**: Skeleton screens for data-heavy views, spinner for quick actions
- **Empty States**: Friendly illustrations with clear CTAs to add data
- **Offline Indicator**: Persistent banner when offline with sync status

---

## Accessibility & Localization

- **Language Toggle**: Prominent switch in header, persists selection
- **Text-to-Speech Ready**: Semantic HTML, proper heading hierarchy, ARIA labels
- **Keyboard Navigation**: Full support with visible focus indicators (ring-2 ring-offset-2)
- **Color Contrast**: All text meets WCAG AAA where possible (minimum AA)
- **Touch Targets**: Minimum 44x44px for all interactive elements
- **Low-Bandwidth**: Progressive image loading, critical CSS inline, lazy-load below fold

---

## Visual Patterns for User Roles

### Patient View
- **Simplified Navigation**: Focus on "My Plan", "Cost Estimate", "Find Help", "Documents"
- **Large Typography**: Body text at 18px minimum for readability
- **Encouraging Visuals**: Soft gradient backgrounds in cards, progress celebration animations
- **Help Tooltips**: Persistent "?" icons with plain-language explanations

### Clinician View
- **Density Options**: Toggle between comfortable and compact views for data tables
- **Clinical Hierarchy**: Medical data in structured clinical format (diagnosis → staging → protocol)
- **Quick Actions**: Floating action button for common tasks (override, refer to navigator)
- **Evidence References**: Inline citations to protocols/guidelines with expand details

### Admin/Hospital View
- **Analytics Focus**: Chart-heavy dashboard with filters and export options
- **Bulk Actions**: Checkbox select with batch operations toolbar
- **Reporting Tools**: Date range pickers, cohort builders, CSV/PDF export
- **System Status**: Health indicators for ML model, API integrations, data sync

---

## Images & Visual Assets

**Iconography**: Material Icons via CDN, consistent 24px size, use outlined variant for secondary actions

**Hero Sections**:
- **Patient Landing**: Calming image of supportive healthcare environment (families, light-filled clinic), overlaid with clear value proposition text and primary CTA
- **Clinician Portal**: Professional medical imagery (stethoscope on desk, modern clinic technology) conveying clinical expertise

**Illustrations** (for empty states, onboarding):
- Friendly, accessible illustration style (not overly corporate)
- Depict financial planning journey, support networks, treatment timelines
- Use brand color palette with generous whitespace

**Document Placeholders**: Clear visual indicators for upload areas (PDF icon, camera for scanning)

---

## Responsive Behavior

- **Mobile-First**: Design for 375px viewport, enhance for larger screens
- **Breakpoints**: sm:640px (phone landscape), md:768px (tablet), lg:1024px (desktop), xl:1280px (wide)
- **Touch Optimization**: Bottom navigation on mobile, larger spacing between interactive elements
- **Offline Capability**: Visual sync status, clear indication of cached vs. live data

---

## Motion & Animation

**Minimal, Purposeful Only**:
- **Page Transitions**: Simple fade (200ms) between views
- **Loading**: Gentle pulse on skeleton screens
- **Success**: Brief scale animation (150ms) on confirmation
- **NO**: Elaborate hover effects, parallax, or decorative animations that may distract from clinical tasks

---

## Clinical Safety Visual Cues

- **Prediction Confidence**: Color-coded confidence levels (high: green border, medium: amber, low: red)
- **Requires Approval**: Yellow banner with "Clinician Review Required" badge
- **Audit Trail**: Subtle timestamp and user badge on all financial recommendations
- **Override Indicator**: Lock icon with strikethrough when clinician manually adjusts

This design system prioritizes clinical safety, accessibility, and operational efficiency while maintaining empathetic support for patients navigating financial challenges during cancer treatment.