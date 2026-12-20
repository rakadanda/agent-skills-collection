# antislop skills — detail

What each of the seven skills covers and the pattern names it checks. The core loads for UI, copy, or code-comment work; the other six load only when a task needs them. Main guide: `GUIDE.md`.

## antislop

All 40 rules and the Delivery Gate live here, so every matching task gets them whether or not you pick anything else; the six skills below add depth to it.

## antislop-ui

Load it when the AI builds or restyles anything you can see: color, layout, cards, buttons, motion. Sized media and load priority are built in.

| What it covers | The patterns it names |
|----------------|-----------------------|
| Visual & Color | Generic Blue-Purple Gradient, Excessive Glassmorphism, Excessive Border Radius, Overly Soft Shadows, Glow Everywhere, Background Grid, Dark Mode Default for No Reason, Too Many Colors in the Palette, Excessive Accent Color, Sterile Default |
| Layout & Components | Monotonous Template Layout, Copy-Paste Feature Cards, Nested Boxes, Bento Grid, Uniform Spacing, "How It Works" Always 3 Steps, "Trusted By" Logo Bar, "Most Popular" Pricing Card, Demo Without a Product, 4-Column Template Footer, Uniform Section Rhythm |
| Decorative Elements | Generic AI Icons, Lucide Icons, Emoji as Decoration, Small Arrows on Every Button, Colored Left Stripe, AI Capsule Badges, Eyebrow Badge Above the Headline, Decorative Status Dot, Generic AI Typography, Fake Terminal Window, Illustrations With No Connection |
| Structural & Flow | Dead Navigation, Non-Functional Controls, Placebo Controls, Sections That Fill a Template |
| App & Dashboard | Default Dashboard Shell, Scaffold Sidebar, Stat Cards With Invented Numbers, Filler Activity Feed, Charts Without a Question, Generic Table Columns, Filler Data in Fields and Columns, Placeholder Empty and Loading States |
| Motion | Endless Pulses and Loops, Template Animations Stacked |
| Performance | Unsized Media That Shifts the Layout, Hero Image Loaded Like Any Other Image, Render-Blocking Third-Party Script |
| Page Basics | Web Baseline Checklist |

## antislop-copywriting

Load it when the AI writes or edits text: headlines, buttons, emails, or a page of prose. It removes the excited, empty voice and the made-up numbers.

| What it covers | The patterns it names |
|----------------|-----------------------|
| Tone & Voice | Empty AI Vocabulary, Significance Inflation, Empty Claims and Social Proof with No Evidence, Weasel Attributions, Persuasive Authority Tropes, Chatbot Closers, Fake-Candid Openers, Signposting Announcements, Temporal Runway Clichés, All-Caps Emphasis, Actorless Passive, Inanimate Subject, Human Verb, Chatbot Openers, Teaser Reveals, Scene-Setting Hypotheticals, Faux-Intimate Reader Address, Audience Sweep, Straw-Man Setup, Copula Avoidance, Vague Quantifiers, Nominalized Verbs |
| Rhythm & Structure | Rule of Three Overuse, Negative Parallelism and Tailing Negations, Aphorism Formulas, Staccato Drama, Theatrical Takeaways, Synonym Cycling, False Ranges, Deferred Subject, Self-Answered Questions, Participial Tack-Ons, Anaphora Stacks, Escalation Tails, Mic-Drop Closers, Summary Echo, Reflexive Concession |
| Honesty & Evidence | Fabricated Specifics, Speculative Gap-Filling, Generic Positive Conclusion, Knowledge-Cutoff Disclaimers |
| Hygiene & Markdown | Em Dashes, Boldface Overuse, Excessive Quotation Marks, Inline-Header Lists, Title Case in List Elements, Emojis in Headings, Filler Phrases, Excessive Hedging, Colon-Reveal Headings, Template Section Names, Bullets for an Argument, Exclamation Stacking, Line-Per-Sentence Posts |

## antislop-human

Load it when real people have to use the result. Readable colors, keyboard use, visible focus, button states, the pointer cursor and other interaction affordances, WCAG 2.2 references, and the contrast checker.

| What it covers | The patterns it names |
|----------------|-----------------------|
| Color & Contrast | Low-Contrast Text, Text Over a Photo or Gradient, The Grey-on-Grey Hallucination, Non-Text Contrast |
| Keyboard | Removed Focus Outline, Mouse-Only Patterns, Broken Tab Order |
| Focus & States | Weak or Invisible Focus Indicator, Color-Only Feedback, Missing UI States |
| Zoom & Mobile Use | Text That Cannot Zoom, Mobile Keyboard Covers the Form |
| Interaction Affordances | Clickable Without a Pointer Cursor, Div or Span Pretending to Be a Control, Icon-Only Control With No Name, No Hover, Active, or Disabled State, Motion That Ignores the User Setting, Form Field Without a Real Label, Missing Page-Level Semantics (whole documents only) |

## antislop-layoutmobile

Load it when the same page has to work on a phone and on a desktop. Reflow, breakpoints, overflow, tap targets, mobile navigation.

| What it covers | The patterns it names |
|----------------|-----------------------|
| Breakpoints | Desktop-Only Layout, Breakpoint Driven by Device List, Mobile Styled Last, Two-State Layout |
| Scale & Sizing | Desktop-Sized Everything, Fixed Pixel Type, 100vh Sections, Huge Empty Padding |
| Grids & Stacking | Columns That Don't Collapse, Fixed-Width Grid, Forced 12-Column |
| Overflow | Horizontal Scroll Leak, Overflow Hidden Clipping, Fixed-Width Children |
| Tap Targets | Under-Sized Targets, Targets Too Close, Hover-Only Interactions |
| Mobile Navigation | Nav That Stays Desktop, The Bare Hamburger, Bottom Nav That Eats Content, Sticky Nav Steals the Screen |

## antislop-code

Load it when the AI writes or reviews code comments. It removes the ones an AI adds out of habit and keeps the ones that carry information.

| What it covers | The patterns it names |
|----------------|-----------------------|
| Comments That Add Nothing | Decorative Separators, Restating the Obvious, Workflow Narration, Empty Labels, Vague Placeholders, Signature Echo, Decorative Emoji, End Markers |
| How It Should Read | The Over-Explained Comment, Line-by-Line Narration, Stiff or Loud Wording |

## antislop-pixel

Load it when the user wants a page reproduced from a reference, or a measured design spec from one. It takes a screenshot, a live link, or a recording and returns HTML and CSS, or `design.md`.
