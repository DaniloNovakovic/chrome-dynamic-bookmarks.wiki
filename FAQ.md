## Contents

- **New users**
  - [What is "regExp" field and how does it work?](#what-is-regExp-field-and-how-does-it-work)

## Contact, Feedback, Support

See [[Wiki Home|home]].

## What is *regExp* field and how does it work?

`regExp` (short for the regular expression) is a rule upon which it is determined if the URL that you are currently on should be updated.

For example, let's say that your `regExp` was `crunchyroll.com/gintama`.

If you were on a `http://www.crunchyroll.com/gintama/episode-182-screw-popularity-votes-534414`, then that link would match our `regExp` because `crunchyroll.com/gintama` is contained in this URL, and in turn, our bookmark would be updated.

But if you were on, let's say, `https://github.com/DaniloNovakovic/chrome-dynamic-bookmarks`, then it would NOT match our `regExp`, hence our bookmark would not be updated.
