# Sandbox

A space for experiments. Everything here is **disposable**.

This is where experiments go: trying out a section, a standalone component, a
quick HTML page to test an idea, a variant that may not survive.

## Rule

Nothing here is final. If something works and you will reuse it, **promote it**:

    sandbox/header-test/header.html       →   source/templates/components/header.html
    sandbox/email-v3/welcome.html         →   source/templates/email/welcome.html
    sandbox/pricing-section/pricing.jsx   →   apps/web/...

Whatever stays here can be deleted without a second thought. If you hesitate
to delete something, it is no longer an experiment: promote it.

## Organization

One folder per experiment: each request, or each group of similar things, gets
its own. Nothing loose at the root. This is the exception to the three-siblings
rule: here the folder starts with the first one.

    sandbox/new-header/
    sandbox/pricing-variants/

Descriptive names are enough: this is a workspace, not an archive.
