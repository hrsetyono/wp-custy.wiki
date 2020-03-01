## Blank Customizer Panel

Potential cause:

- Missing default value. You need to add this [via different filter](Default-Value).
- Wrong format of default value. Check the "Value Format" section of each type for the right format.

## Fatal Error: Value for option XXX is null

Potential cause:

- You recently renamed an option in Header / Footer items.

    - This cause `header_placements` or `footer_placements` data in Database to be corrupted.
    - The solution usually requires Resetting the whole customizer by clicking the Refresh button at the top of any panel.