# Telemedicine Patient Identity Verification sample for Windows Python

Confirm a patient is the person they claim to be before a virtual consultation starts.

Telemedicine Patient Identity Verification is a common need for teams building with Windows (Python). This project gives you a working base that uses the FaceOnLive SDK.

## About this use case

Before a consultation the clinician needs confidence that the patient is who they say they are. Keep patient images out of logs and limit who can read the result.

## Highlights

- Patient identity check before video visits
- Matching against the ID document or insurance card
- Protecting patient records from impersonation
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Requirements

- Python 3
- Windows 10 or Windows 11
- The FaceOnLive Windows liveness package

## Quick start

1. Download the SDK files from [Face-Liveness-Detection-SDK-Windows releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Create a virtual environment so the SDK dependencies stay isolated from other projects.

## Project layout

```
face-telehealth-id-windows-python/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

This is a starting point, not a finished product. Tune the match and liveness thresholds to your own risk policy.
