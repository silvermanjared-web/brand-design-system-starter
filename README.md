![One change, every button.](assets/cover.svg)

# Brand design system starter

**Historical reference.** The [brand context system](https://github.com/silvermanjared-web/brand-context-system) is the current project. This earlier version shows how to carry one design choice into the components that use it.

## Trace a button style

Start with [the design values](design-tokens/tokens.json). Compare them with [the generated CSS](design-tokens/tokens.css), then look at the [button specification](components/button/README.md). Check visible focus, contrast, and the [accessibility guidance](foundations/accessibility.md).

~~~bash
npm run check
npm run tokens:css
~~~

The first command validates the structure. The second rebuilds the CSS variables. If the output changes, review the source values and the generated file together.

The example retains its original palette. [My current portfolio guide](https://github.com/silvermanjared-web/growth-architecture-os/tree/main/08-brand-and-voice) covers Jared Silverman’s personal identity.

[Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) · [Jared Silverman](https://github.com/silvermanjared-web) · [Security](SECURITY.md) · [Usage terms](USAGE.md)
