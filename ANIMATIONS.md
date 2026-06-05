# Animation and Transitions

## CSS Animations

### Scroll Reveal
- Distance: 50px
- Duration: 1000ms
- Easing: default (ease-out)

### Keyframe Animations

#### scroll-left
- Infinite horizontal scroll animation
- 30 second cycle
- Used for workout carousel

## Transitions

### Button Transitions
```css
transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
```

### Form Transitions
```css
transition: all 0.3s ease;
```

## Transform Effects

### Hover Lift
- translateY(-3px) for buttons
- translateY(-5px) for images
- translateY(-8px) for cards

### Scale Effects
- scale(1.05) on image hover
- Smooth cubic-bezier timing

## Backdrop Effects

### Glassmorphism
- backdrop-filter: blur(10px)
- Used on navigation bar
- Subtle background transparency

## Interactive States

- Hover: Lift + shadow enhancement
- Focus: Ring effect + border color change
- Active: Subtle scale down
