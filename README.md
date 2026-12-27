# Uniform abc on Elliptic Curves with Growing Full Rational Torsion

**[Published in certXiv.org](https://certxiv.org/abs/certxiv:2612.00203v1)** · certxiv:2612.00203v1 · 2026-12-27

Tom Maciejewski · [Linked PDF](article.pdf) · [LaTeX source](article.tex) · [Original verification snapshot](https://github.com/tommac/abc-growing-torsion/tree/b6191d340dbf0a2bb05093e2f32ae02ab438901d)

certXiv reports TCB-2 for the article. The TCB-2 replay checked finite computations at the linked commit. The general theorems rely on the written proofs.

Uniform number-field abc is equivalent to a conductor and discriminant inequality on elliptic curves with split multiplicative bad reduction and all points of a growing torsion level rational. The logarithm of the required level may grow at any prescribed sublinear rate in the logarithmic j-height. A local transfer estimate tracks the error and yields sequences excluding a bounded additive error at exponent six.

The script checks finite cases only. The general mathematical arguments are written proofs.

## Replay

Use Python 3.9 or later with only its standard library.

~~~sh
shasum -a 256 -c SHA256SUMS
python3 -I -B verify_growing_torsion.py
~~~

## Suggested citation

Tom Maciejewski. “[Uniform abc on Elliptic Curves with Growing Full Rational Torsion](https://certxiv.org/abs/certxiv:2612.00203v1).” *certXiv*, 2026, certxiv:2612.00203v1. [BibTeX](citation.bib)

The distribution PDF adds a clickable edition link on page one. The archived edition at certXiv preserves the original submission. The mathematical text is identical.
