# Offenses and warnings

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

Charges on a citation — including warning-only lines.

![Citation Offenses tab](images/citation-offenses.png)

## Offenses tab

On citation detail, open **Offenses** to add, edit, or review charge lines.

Typical offense fields include:

| Field | Meaning |
|-------|---------|
| **Offense / statute** | What the person is cited for (agency offense codes) |
| **Level** | Offense level when shown |
| **Is Warning** | This line is a **warning**, not a charging citation line |
| **Probable cause** | One statement per offense when the court issues warrants. The issue dialog prefills a Class C catalog statement. A court with **Court issues warrants** off certifies the citation without a probable cause statement |

A citation can mix citation offenses and warning offenses depending on your agency practice. Search’s **Offense Type** filter helps find tickets with citation vs warning mixes.

## Warnings vs citations

| Choice | Effect |
|--------|--------|
| **Is Warning = yes** | Warning treatment for that line (reporting; usually **no** court violation) |
| **Is Warning = no** | Charging offense that may create a **court violation** when Court is used |

Follow your agency policy for when to warn vs cite. The software records the choice; it does not replace officer judgment.

Multi-offense citations can produce **multiple** court violations — one per charging line — depending on configuration.

## Tips

- Choose the specific statute. Generic category codes such as THEFT CLASS C and ASSAULT CLASS C are retired and do not create a court charge. Citations dated after the start of November 5, 2026 no longer offer those codes.
- CITY ORDINANCE VIOLATION is a placeholder, not an ordinance. Citations dated after the start of November 6, 2026 no longer offer it. A citation that already uses it keeps that link until you select the real ordinance.
- Compliance dismissal can name these charges: operate a vessel with an expired certificate of number (Parks and Wildlife Code 31.021), fail to possess a commercial learner permit and driver license (Transportation Code 522.011(a)(2)(A)), and a commercial learner permit holder not accompanied by a qualified commercial driver (522.011(a)(2)(B)). The combined commercial learner permit operation violation is no longer offered on new citations.
- Add all offenses for the stop before issuing so court import sees a complete set.
- Primary path is the **Offenses** tab on the citation; use Offense Search from the header only when looking up codes outside the module — see [Header and user menu](../../getting-started/header-and-user-menu.md).
- Voiding a **court case** later is a Court action, not an Offenses-tab “void citation” — see [Citation to court](citation-to-court.md).

## Related

- [Draft to Issued](draft-to-issued.md)
- [Citation to court](citation-to-court.md)
