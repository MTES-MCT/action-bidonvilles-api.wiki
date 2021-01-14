```sql
BEGIN;
/* clean plans */
DELETE FROM plans2 WHERE plan_id IN (56);

/* clean history */
DELETE FROM plans_history WHERE (SELECT COUNT(*) FROM plans2 WHERE plans_history.plan_id = plans2.plan_id) = 0;

/* clean audience */
DELETE
FROM audiences
WHERE
    (SELECT
        COUNT(*)
    FROM plan_states ps
    WHERE
        (fk_audience_in = audience_id) OR (fk_audience_out_positive = audience_id) OR (fk_audience_out_abandoned = audience_id) OR (fk_audience_out_excluded = audience_id)
    ) = 0;

/* clean indicateurs */
DELETE
FROM indicateurs_droit_commun idc
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_commun = idc.indicateurs_droit_commun_id) = 0;

DELETE
FROM indicateurs_education ie
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_education = ie.indicateurs_education_id) = 0;

DELETE
FROM indicateurs_formation if
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_formation = if.indicateurs_formation_id) = 0;

DELETE
FROM indicateurs_logement il
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_logement = il.indicateurs_logement_id) = 0;

DELETE
FROM indicateurs_sante "is"
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_sante = "is".indicateurs_sante_id) = 0;

DELETE
FROM indicateurs_securisation "is"
WHERE (SELECT COUNT(*) FROM plan_states WHERE fk_indicateurs_securisation = "is".indicateurs_securisation_id) = 0;

/* clean locations */
DELETE FROM locations WHERE (SELECT COUNT(*) FROM plans2 WHERE plans2.fk_location = locations.location_id) = 0;

COMMIT;
```