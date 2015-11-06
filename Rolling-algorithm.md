The rolling follows the following algorithm:

Get the per-day settings.
For each day get the (vegetarian or non-vegetarian) food with the oldest last_time cooked timestamp, which is below the entered cooking time.
If this is not unique take one of the detected dishes randomly.
