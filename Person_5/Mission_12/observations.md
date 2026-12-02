# Mission 12 - Observations

## Prediction
I expected Alice and Bob, as members of the securelab group, to read the incident file. I expected an unrelated user to be denied access.

## Experiment
I created the securelab directory structure, configured ownership and permissions, and tested access using Alice, Bob and nobody.

## Observation
- Alice successfully read the incident file.
- Bob successfully read the incident file.
- The user nobody received Permission denied when trying to list the secrets directory.

## Security Concept
Linux discretionary access control (DAC) uses file ownership, groups and permission bits to determine access.

## Defense
The 750 directory permission and 640 file permission restrict access to authorized users.

## Verification
The ls -l and ls -ld commands confirmed the configured ownership and permissions. The access tests confirmed that group members could read the file and nobody could not access the secrets directory.

## Reflection
Without these restrictions, unrelated users might be able to access sensitive information. Appropriate ownership and permissions reduce this risk.
