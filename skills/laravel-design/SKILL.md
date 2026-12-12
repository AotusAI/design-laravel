---
name: Laravel (Blade, Livewire, Inertia) design rules
description: Laravel (Blade, Livewire, Inertia) design edit rules. Use when editing Laravel source from Design Mode or for design changes in that stack.
trigger: manual
---
# Laravel (Blade, Livewire, Inertia): Design Mode edit rules

Laravel. Blade components live in resources/views/components/ (x-name tags); class components in app/View/Components. Livewire components pair a class in app/Livewire with a view.
Change Tailwind classes in the Blade template; keep {{ }}, {!! !!}, @directives and $attributes->merge() intact (merge classes into it, do not replace it).
Text goes through __() or @lang when the file already does; edit lang/ files for text changes.
With Inertia, pages live in resources/js/Pages and follow the React or Vue rules.
