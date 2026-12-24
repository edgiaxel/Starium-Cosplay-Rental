# Costume Rental Web — Design Direction

## Status

Final direction, documented from the existing interface. The current cleanup is a **draft safety pass**: it removes demo account autofill only. It does not restyle screens.

## Product character

A practical costume rental storefront with a small celestial identity already present in the login experience. Keep the product clear and useful first; use the space theme as a restrained visual signature.

**Dials:** Energy 2 / Rhythm 2 / Motion 1. Keep pages calm, repeat familiar spacing, and use motion only for short feedback or disclosure transitions.

## Visual system

- **Canvas and surfaces:** existing charcoal/gray Tailwind scale (`gray-900`, `gray-800`, `gray-700`). Reserve the darkest tone for page backgrounds and use lighter surfaces for grouped content.
- **Brand color:** indigo for primary actions, active navigation, and focus states.
- **Secondary accent:** pink for selected brand details. Do not use it as a second primary action color.
- **Status colors:** red, yellow, and green only for destructive, caution, and success states. Pair each color with text or an icon.
- **Typography:** Figtree with the existing sans-serif fallbacks. Use clear title/body/metadata size steps; do not add display fonts.
- **Shape and depth:** retain the current modest rounded corners and shadows. Product photos and listing details should lead catalog pages; avoid decorative glow and repeated glass effects.
- **Layout:** keep store, renter, customer, and admin tasks distinct. Use compact aligned forms and tables for management; give catalog listings room for images and price details.

## Interaction and access

Use native links, buttons, inputs, and labels. Keep visible focus states and readable contrast on dark surfaces. Confirm destructive actions. Respect reduced-motion preferences for any animated treatment. Do not add controls that imply an action the application does not perform.

## Copy and imagery

Keep existing costume and celestial vocabulary where it supports the storefront identity. Use direct action labels. Do not add sample customer claims, invented inventory, or decorative placeholder content. Confirm rights for product imagery before public reuse.

## Scope rule

Use this direction for future approved UI work. The current archive pass changes only the login demo autofill safety issue; all other visual work remains outside this pass.
