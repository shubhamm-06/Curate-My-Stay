Elementor Global Site Settings: Airbnb Clone

Navigate to Elementor Menu > Site Settings to apply these global configurations.

1. Global Colors

Add these to your Elementor Global Colors palette.

Primary / CTA: #FF385C

Primary Hover: #E31C5F (Add as custom)

Secondary Accent: #00A699

Heading Text: #222222

Body Text: #717171

Borders / Dividers: #DDDDDD (Add as custom)

Soft Borders: #EBEBEB (Add as custom)

Light Background: #F7F7F7 (Add as custom)

White (Main BG): #FFFFFF (Add as custom)

Success: #008A05 (Add as custom)

Warning: #FFB400 (Add as custom)

2. Global Typography

Set your Global Font Family to Plus Jakarta Sans.

Primary (H1 - Hero):

Weight: 700 (Bold)

Size: 48px (Desktop) / 40px (Tablet) / 32px (Mobile)

Line Height: 1.1em

Letter Spacing: -0.03em

Secondary (H2 - Section Titles):

Weight: 600 (SemiBold)

Size: 32px

Line Height: 1.2em

Letter Spacing: -0.02em

H3 (Card Titles / Subtitles):

Weight: 600 (SemiBold)

Size: 20px

Line Height: 1.3em

Text (Body):

Weight: 400 (Normal)

Size: 16px

Line Height: 1.5em

Accent (Small Text / Metadata):

Weight: 500 (Medium)

Size: 14px

Line Height: 1.4em

3. Global Buttons

Typography: Plus Jakarta Sans, 16px, 600 Weight

Text Color: #FFFFFF

Background Color: #FF385C (Hover: #E31C5F)

Border Radius: 12px

Padding: Top/Bottom 14px, Left/Right 24px

Hover Animation Transition: 0.25s

4. Global Form Fields

Note: Use these for standard forms (login/contact). The Pill-shaped search bar will be built manually as a custom component.

Typography: Plus Jakarta Sans, 16px, 400 Weight

Text Color: #222222

Background Color: #FFFFFF

Border Type: Solid, 1px

Border Color: #DDDDDD

Border Radius: 12px

Padding: Top: 13px, Right: 16px, Bottom: 13px, Left: 16px (This exact padding combined with 16px font and 1.5em line-height creates a perfect 52px total height).

5. Layout

Content Width (Main Container): 1280px

Widgets Space (Grid Gap): 24px

Page Background: #FFFFFF

6. Custom CSS Tokens (Add to Customizer or Custom CSS)

Keep these values handy for manual application on specific widgets:

Design Radii System:

Small: 8px

Medium (Default): 12px

Large: 16px

Pill (Search bars): 999px

Shadow System:

Soft Shadow (Search bar default): 0 2px 8px rgba(0,0,0,0.08)

Medium Shadow (Search bar hover/Dropdowns): 0 6px 20px rgba(0,0,0,0.12)

Card Hover Motion (CSS to apply to loop grids):

.airbnb-card {
  transition: all 0.25s ease;
}
.airbnb-card:hover {
  transform: translateY(-2px);
}
