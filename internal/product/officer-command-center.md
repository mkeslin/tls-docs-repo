# Officer Command Center

> Moved from the customer CAD guide (`customer/cad/officer-command-center.md`) during the CAD documentation reorganization. The Officer Command Center is shown only to Thin Line full support, so it is documented here rather than in customer docs. Design notes: [Patrol officer command center](../backlog/design/patrol-officer-command-center.md).

The header **PATROL** button opens the Officer Command Center. This release shows it to Thin Line full support only. Agency officers do not see it.

Starting a stop creates a CAD call. The start actions stay off unless that person can self-dispatch or has full CAD modify. The API applies the same rule.

A supervisor with the patrol supervisor claim, and full support, can open **Patrol Stops** and review stops, including overdue ones. Shift location is on the officer’s profile.

The step-by-step stop workflow (lookup, cite, trespass, close-out) is not written here yet.
