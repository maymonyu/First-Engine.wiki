# Summary
For each 'tzvir' in our data, we're going to perform a series of actions in order to retrieve a score of some form.

1. Getting all findings inside each polygon of a 'tzvir'
    * result:
      * if any polygon found: (tzvir, [(finding1, polygon1), (finding2, polygon2) ...] )
      * else: jump to constitution stage
2. Cross-check the identification property of the 'tzvir' and each finding.
    * result:
      * on match: (finding1, polygon1, factor = +1)
      * else: (finding1, polygon1, factor = -1)

