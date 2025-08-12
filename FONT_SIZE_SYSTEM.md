# Uniform Font Size System

## Standard Typography Scale

### Headings
- **H1 (Main page titles)**: `text-2xl sm:text-3xl lg:text-4xl` (24px → 32px → 36px)
- **H2 (Section headers)**: `text-xl sm:text-2xl lg:text-3xl` (20px → 24px → 30px)  
- **H3 (Subsection headers)**: `text-lg sm:text-xl lg:text-2xl` (18px → 20px → 24px)
- **H4 (Minor headers)**: `text-base sm:text-lg` (16px → 18px)
- **H5 (Small headers)**: `text-sm sm:text-base` (14px → 16px)
- **H6 (Tiny headers)**: `text-sm` (14px)

### Body Text
- **Primary paragraphs**: `text-sm sm:text-base` (14px → 16px)
- **Secondary text**: `text-xs sm:text-sm` (12px → 14px)
- **Caption/Helper text**: `text-xs` (12px) - Use sparingly

### Interactive Elements
- **Primary buttons**: `text-sm sm:text-base font-bold`
- **Secondary buttons**: `text-sm font-medium`
- **Links**: `text-sm sm:text-base`
- **Form labels**: `text-sm font-medium`
- **Navigation**: `text-sm font-medium`

### Card Content
- **Card titles**: `text-base sm:text-lg font-bold`
- **Card descriptions**: `text-sm text-muted-foreground`

## Implementation Rules
1. Always include responsive variants for better mobile experience
2. Avoid `text-xs` for primary content (accessibility)
3. Use `font-bold` for headings, `font-medium` for emphasis
4. Consistent spacing with font sizes using mb-4, mb-6, etc.
