# Upstream references

This file collects glibc discussions and process documentation relevant to an
`en_BE` submission. It records precedent, including arguments against adding
language and territory combinations. It is not evidence that glibc has already
accepted the case for `en_BE`.

## Earlier discussions

### No `en_BE` proposal found

No earlier `en_BE` proposal was found in the Sourceware `libc-alpha`,
`libc-locales`, or Bugzilla archives as of 26 August 2026. This is a search
result, not proof that no discussion exists. Old messages are split across
several archive systems and search engines do not index all of them reliably.

### `en_NL`, English for the Netherlands

The 2016 `en_NL` proposal, [Bug 14085], is the closest known precedent. It was
not merged and `en_NL` is absent from the current glibc `SUPPORTED` file.

The review asked why users could not combine existing locales with separate
`LC_*` variables. The replies identified the limitation relevant to `en_BE`:
some categories contain both language-dependent and territory-dependent data.
In particular, `LC_TIME`, `LC_ADDRESS`, and `LC_MONETARY` cannot always be
assembled from whole-category overrides.

Useful messages from that thread:

- [Initial patch] describes the intended English-language and Dutch-territory
  combination.
- [The case against a pre-built locale] asks why `LC_*` overrides are not
  sufficient.
- [Language and territory are mixed inside categories] lists which fields are
  language-dependent and which are territory-dependent.
- [Follow-up discussion] considers a new glibc mechanism for composing fields
  from two locales. That mechanism was only a proposal and is not available
  today.
- [The usability objection] asks how a novice user is expected to configure a
  collection of overrides.
- [The reply to the usability objection] argues that desktop environments
  should expose category selection and warns about locale installation size.

This discussion supports a narrow argument for `en_BE`: category overrides can
change whole categories, but cannot produce English names and Belgian formats
inside the same category. The fact that `en_NL` was not merged also warns us
that this argument may not persuade reviewers on its own. Distribution and
installer integration remain important parts of the case.

### `en_RU`, English for Russia

In 2009, [Bug 10035] proposed `en_RU`. One reviewer opposed adding every
language and country combination and recommended a Russian locale with
`LC_MESSAGES=en_US.UTF-8` instead. This is the clearest older statement of the
"combinatorial explosion" objection that an `en_BE` submission may receive.

The answer for this project is documented in [Locale data decisions]: changing
`LC_MESSAGES` selects English messages, but it does not create the mixed
language and territory fields needed by `LC_TIME`, `LC_ADDRESS`, and
`LC_MONETARY`. It also does not make English plus Belgium selectable as one
locale in distribution installers.

## Recent locale submissions

These are useful examples of the mechanics and level of review, rather than
direct precedents for `en_BE`:

- [`scn_IT` patch and review] and the [merged commit]. Review covered locale
  syntax, copied categories, and the scope of the submission.
- [`ltg_LV` patch series] added a language code, locale source, tests, and a
  `SUPPORTED` entry.
- [`tok` patch] included the locale source and its legal provenance.

## Official process

- [Get involved with glibc] identifies `libc-locales` as the list for locale
  changes and patches.
- [Contribution checklist] covers patch format, testing, ChangeLog-style commit
  messages, and review.
- [Developer Certificate of Origin] explains the `Signed-off-by` certification
  used for glibc contributions.
- [libc-locales archive] contains locale-specific review.
- [libc-alpha public inbox] has a better threaded view and full-text search for
  development discussions.
- [glibc Bugzilla] tracks locale requests under the `localedata` component.

## Searching the archives

Sourceware's archive interface is austere. These routes are less painful:

1. Start with the public-inbox search for broad development threads. For
   example, use `en_NL`, `"new locale"`, or `lang territory` in the search box.
2. Use a web search when public-inbox misses older Mailman pages:
   `site:sourceware.org/pipermail/libc-alpha en_NL locale` or
   `site:sourceware.org/pipermail/libc-locales "en_BE"`.
3. Search Bugzilla for product `glibc`, component `localedata`, then follow the
   bug number back into the mailing-list archives.
4. Once one message is open, use its "Previous message by thread" and "Next
   message by thread" links. Date navigation often leaves the discussion.
5. Check whether a proposal merged by searching the current
   [`localedata/SUPPORTED`] file and the [glibc commit log]. A posted patch is
   not an accepted patch.

[Bug 14085]: https://sourceware.org/bugzilla/show_bug.cgi?id=14085
[Initial patch]: https://sourceware.org/pipermail/libc-alpha/2016-April/070452.html
[The case against a pre-built locale]: https://sourceware.org/pipermail/libc-alpha/2016-April/070454.html
[Language and territory are mixed inside categories]: https://sourceware.org/pipermail/libc-alpha/2016-April/070458.html
[Follow-up discussion]: https://sourceware.org/pipermail/libc-alpha/2016-April/070472.html
[The usability objection]: https://sourceware.org/pipermail/libc-alpha/2016-April/070459.html
[The reply to the usability objection]: https://sourceware.org/pipermail/libc-alpha/2016-April/070474.html
[Bug 10035]: https://sourceware.org/pipermail/glibc-bugs/2009-June/009874.html
[Locale data decisions]: LOCALE-DATA.md
[`scn_IT` patch and review]: https://inbox.sourceware.org/libc-alpha/20240515183946.57222-1-dapal@debian.org/
[merged commit]: https://sourceware.org/git/?p=glibc.git;a=commit;h=eb370158794d7c64740a257ab2246ab46b90306a
[`ltg_LV` patch series]: https://inbox.sourceware.org/libc-alpha/20240605141743.14154-1-git@augustin.de/
[`tok` patch]: https://inbox.sourceware.org/libc-alpha/20240107172527.200418-1-git@augustin.de/
[Get involved with glibc]: https://sourceware.org/glibc/involved.html
[Contribution checklist]: https://sourceware.org/glibc/wiki/Contribution%20checklist
[Developer Certificate of Origin]: https://sourceware.org/glibc/wiki/LegalWithDCO
[libc-locales archive]: https://sourceware.org/pipermail/libc-locales/
[libc-alpha public inbox]: https://inbox.sourceware.org/libc-alpha/
[glibc Bugzilla]: https://sourceware.org/bugzilla/query.cgi
[`localedata/SUPPORTED`]: https://sourceware.org/git/?p=glibc.git;a=blob;f=localedata/SUPPORTED;hb=HEAD
[glibc commit log]: https://sourceware.org/git/?p=glibc.git;a=log;hb=HEAD
