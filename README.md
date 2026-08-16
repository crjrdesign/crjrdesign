## Charlie Johnson

Staff product designer and design engineer. I work in the seam between design
and implementation: the token layer, the design system, the components other
people build on top of.

Most of the interesting decisions in that job turn out to be engineering
decisions, so I make them in code.

### Currently

Rebuilding [crjr.design](https://crjr.design) as a static Astro site that
publishes its own component registry. The components the site runs on and the
components other projects install are the same source. Nothing reaches the
registry that the portfolio does not already use, which keeps the system honest
about what is actually reusable.

### How I work

**Constraints belong in the compiler, not the documentation.** The token layer
deletes Tailwind's default palette, type scale, and shadows outright. After
that, `text-sm` and `bg-red-500` do not exist and cannot be reached for by
habit. A rule nobody can break is worth more than a rule everybody has to
remember.

**Measured, not asserted.** Every contrast ratio in the system is computed and
written next to the token it describes. When the brand blue landed at 3.81:1,
the fix was to split the token by job, bright for focus rings and fills, deeper
for text, rather than to round the number up and move on.

**A green build proves nothing.** Checks that fail can print the same
reassuring output as checks that pass. I assert on positive evidence: the
compiled CSS contains what it should and omits what it should not.

**Second use, not first prediction.** A component earns its way into the shared
layer when something else actually needs it.

### Repositories

**[crjr-design](https://github.com/crjrdesign/crjr-design)** is the portfolio
rebuild and the registry that ships with it. Astro, Tailwind v4, static, light
mode only, no italic anywhere. Work in progress and public while it happens.

Some projects are private. Happy to walk through them.

### Elsewhere

[crjr.design](https://crjr.design)
