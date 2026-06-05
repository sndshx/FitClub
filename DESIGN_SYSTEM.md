# Design System Documentation

## Color Variables

```css
--primary-color: #6366f1;        /* Main brand color - Purple */
--primary-color-dark: #4f46e5;   /* Darker shade for hover states */
--text-dark: #1e1b4b;            /* Primary text color */
--text-light: #64748b;           /* Secondary text color */
--extra-light: #f1f5f9;          /* Light background */
--white: #ffffff;                /* Pure white */
```

## Shadow System

- `--shadow-sm`: Subtle shadows for cards and buttons
- `--shadow-md`: Medium elevation for interactive elements
- `--shadow-lg`: Large shadows for highlighted sections

## Typography

- Font: Poppins
- Weights: 400, 500, 600, 700
- Line heights: 1.5, 1.75, 4rem for headings

## Components

### Buttons
- Primary: Gradient background, uppercase text, letter-spacing
- Hover: Lift effect (translateY -3px), enhanced shadow
- States: Active, hover, disabled

### Cards
- Border-radius: 12px
- Background: Gradient with transparency
- Border: 1px solid rgba color
- Hover: Lift effect, shadow increase

### Navigation
- Glassmorphic effect with backdrop-filter
- Subtle shadow
- Responsive for mobile and desktop
