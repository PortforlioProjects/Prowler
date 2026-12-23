# AWS Security Posture Assessment (Prowler)

I scanned my own AWS lab account with Prowler (open source), mapped
results to CIS benchmarks, fixed what was safe to fix and documented
the rest.

## Results
- Before: 23 failed / 58 passed
- After: 14 failed / 80 passed

## What I fixed
- IAM password policy: length 14, complexity, 90-day expiry, reuse 24
- Created support and security audit roles

## Accepted risks (not changed)
- Admin policy on the project's managed role: removing it could lock
  me out of the account
- Organization-level and service-specific checks not relevant to a lab

## Limitations
- Single account, one region, point-in-time scan
- Next: schedule scans and track findings over time

## Screenshots
(before / after)

##Before fixing 

<img width="831" height="553" alt="image" src="https://github.com/user-attachments/assets/3705a2b0-a2a2-43ec-be6a-2ee794d91f6a" />
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/12d0f1ce-1650-44fb-ad34-dc96d828e6cf" />

##Fixing passwork policy

<img width="1425" height="71" alt="image" src="https://github.com/user-attachments/assets/75f50e21-de25-4bd3-9bb9-08282fa2e772" />
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/5471d8c5-2802-4b22-ab37-627e424ebcfc" />

##Scanning after fixes

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/76ebae60-5adc-48b9-9b51-c1283ddc7d69" />

IAM fixes alone

<img width="758" height="268" alt="image" src="https://github.com/user-attachments/assets/a91e6bf1-3167-43c6-8bd1-3b6f7d1f425c" />
