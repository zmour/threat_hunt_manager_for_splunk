# Threat Hunt Manager for Splunk

**Download:** [threat_hunt_manager_for_splunk-1.0.0.tgz](https://github.com/zmour/threat_hunt_manager_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Ready hypotheses with their searches, a hunt log, ATT&CK coverage, and the follow-up from each hunt to a detection or a data gap.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: data in the CIM data models
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on a search head. Nothing to set. Open Hypotheses and pick one.

## What it writes

Hunts and history, in the KV store of the app.

## Limits

- The ready searches are starting points: normal activity shows in them.
- Coverage says that someone hunted a technique, not that you would detect it.

## MITRE ATT&CK

(c) 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation. See LICENSES/attack.txt.

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Coverage](.github/screenshots/2_coverage.png)

![Library](.github/screenshots/3_library.png)

![Record](.github/screenshots/4_record.png)

![Guide](.github/screenshots/5_guide.png)
