# Nesqly – Marketing Attribution (Google Tag Manager template)

Nesqly's first-party attribution tracker for GTM. Captures UTMs and ad click IDs, tracks conversions with value and currency, and auto-captures the forms (beta) and buttons you pick in Nesqly's Visual Picker, no dataLayer or code needed. Pushes clean events to your dataLayer for GA4 and ad tags, and shares one event_id with the Nesqly server tag so each conversion counts once. Consent-aware.

A sandboxed custom tag template for Google Tag Manager **web** containers.

## Set up

1. Add the template to your web container (from the Community Template Gallery, or
   **Templates → Tag Templates → New → ⋮ → Import** with `template.tpl`).
2. Create one tag from it:

   | Field             | Value                                              |
   | ----------------- | -------------------------------------------------- |
   | Event Mode        | Init                                               |
   | Site Key          | Your public site key from Nesqly (`site_public_…`) |
   | Endpoint Base URL | `https://nesqly.com` (the default)                 |
   | Trigger           | Initialization – All Pages                         |

3. For each conversion, add a tag with Event Mode **Track event** and the conversion's event name,
   triggered by your confirmed success event (not a button click).
4. Check it in GTM Preview (Preview traffic is recorded as test data), then publish.

If Nesqly already installed its tag in this container (through its GTM connection or its import
file), do not add this template again: the tracker would run twice.

## Consent

The tag always waits for `analytics_storage` to be granted and loads nothing before that. This
holds only when Consent Mode is configured on the site: without Consent Mode, GTM treats
`analytics_storage` as granted and the tag starts immediately. This public version has no setting to
skip the wait. (Nesqly's own GTM connection and import file follow each site's consent mode in
Nesqly instead.)

The tag loads Nesqly's tracker from `https://nesqly.com` only, and its Endpoint Base URL field
accepts no other address. Sites that serve Nesqly through a same-origin proxy (`/_nq`) install with
Nesqly's GTM connection or import file, not this template.

## Permissions

| Permission            | Scope                                                                          |
| --------------------- | ------------------------------------------------------------------------------ |
| `inject_script`       | `https://nesqly.com/ak-attribution.v1.js` only                                 |
| `access_globals`      | Execute `nesqly.initFromGTM` and `nesqly.trackFromGTM`; read/write `dataLayer` |
| `access_consent`      | Read `analytics_storage`                                                       |
| `read_data_layer`     | `gtm.uniqueEventId` and `_nq_bridge`                                           |
| `get_url`             | The page's host                                                                |
| `read_container_data` | Detects GTM Preview, so its traffic is marked as test data                     |

The template holds no site key and no account data: you enter your site key in GTM.

## Releases

`metadata.yaml` lists each release with the full SHA of the commit in this repository that contains
its `template.tpl`. The first commit adds the template; the next commit fills in that commit's SHA.
Pushing keeps SHAs unchanged. If the history is rewritten before the first push (for example, after
Security review changes `template.tpl`), set `sha` again to the commit that holds the final
`template.tpl`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
