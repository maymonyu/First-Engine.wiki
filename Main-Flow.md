### Cross-Checking
For each cluster in our data, we're going to perform a series of actions in order to retrieve a score of some form.

1. Get all findings (did you mean Itur?) inside each polygon of a cluster .
    * result:
      * Find `itur` for each polygon ->  [(itur1 | undefined, polygon1), (itur2 | undefined, polygon2) ...]
        * if all Iturim are `undefined` then move to constitution stage
        * else:
          * Remove polygons which their Itur is `undefined`
      * -----------------------------------------
      * if any polygon found: (cluster , [(finding1, polygon1), (finding2, polygon2) ...] )
      * else: jump to constitution stage
2. Cross-check the identification property of the cluster and each finding.
    * result:
      * on match: (finding, polygon, factor = +1)
      * else: (finding, polygon, factor = -1)
3. Cross-check the profession property of the cluster  and each finding.
    * result:
      * on match: (finding1, polygon1, factor, contextToProfession = true)
      * else: (finding1, polygon1, factor, contextToProfession = false)

### Creating Output

4. Create a constitution key. **(?? which finding to use for the contextToProfession value ??)**
    (for example: - "high-high-0_to_1-1-yes")
5. Get the constitution value for the key.
6. Add the factor **(?? of which finding - each polygon with its own value ??)** to the outputGeoValue value from the constitution.
7. Generate output entity.
    * ['ID', 'hatzvara_quality', 'in_building_quality', 'staying',
'Identification', 'profession', 'number_of_buildings',
'geo_buildings (polygons with value)',
'context_to_profession', 'output_essence_value']

