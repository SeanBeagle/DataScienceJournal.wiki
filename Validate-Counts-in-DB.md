
### **QUESTION:** 
>When I’m doing unique counts on **CF** ASIDs in the isolates from metadata, there were 188 unique patient ASIDs for **M. avium**, **M. chimaera**, **M. intracellulare** or **M.chimaera-intracellulare**. Can you double check those numbers?

- We are looking for *unique* or `DISTINCT` `patients_id's`
- The species to include must be translated into a list of their `taxon` identifiers
- *'CF'* in the question indicates that the samples were `submitted_by` `'CFRDP'`*

```sql
SELECT COUNT(DISTINCT(patient_id)) 
FROM isolate 
WHERE 
  taxon IN ('MINT', 'MAV', 'MCHIM', 'MCHIM-MINT') 
  AND submitted_by='CFRDP';

188
```

### **ANSWER:** 
`188` Samples from the Mycobacterium Avium Complex (MAC) and submitted by the CFRDP were identified.


```python

```
