# Fetch and cascade strategy

| Association | Fetch | Cascade | Justification |
|---|---|---|---|
| Contrat → Paiement | LAZY | ALL + orphanRemoval | A payment has no life without its contract. |
| Agence → Vehicule | LAZY | None | Vehicles survive the deletion of an agency. |
| Agence → Employe | LAZY | None | Employees have their own lifecycle. |
| Vehicule ↔ Equipement | LAZY | None | Equipment is shared; a Set avoids duplicates. |
| Client → Reservation | LAZY | PERSIST | A reservation can be saved with its client; deleting a client must not delete history. |
| Reservation → Vehicule | LAZY | None | The vehicle exists independently. |
| Reservation ↔ Contrat | LAZY | ALL (Reservation side) | A contract exists only for its reservation. |
| Vehicule → Maintenance | LAZY | PERSIST | Maintenance records are created with the vehicle but not deleted automatically. |

## LAZY vs EAGER test (Contrat → Paiement)

With LAZY, loading a contract runs a single `select` on `contrat`; payments are loaded only when the collection is accessed.

With EAGER, the same call adds a `left join paiement` and loads all payments every time, even when they are not needed.

Final choice: LAZY.

## Foreign keys generated

- `paiement.contrat_id_contrat` → `contrat`
- `contrat.reservation_id_reservation` → `reservation` (unique)
- (add the others from your MySQL check)