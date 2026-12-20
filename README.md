# login-anomaly-detector
Rule-based detection of brute-force, password-spraying and unusual logins in simulated authentication logs (Python, pandas).
# Login Anomaly Detector

A defensive security project that detects suspicious activity in login logs
using simple, explainable rules in Python. **All data is simulated.** The
IP addresses come from ranges reserved for documentation and do not belong
to real networks.

## What it does
The simulated log has 4,139 login events over one week: 4,000 normal logins
and 139 planted suspicious events. Three rules look for:
1. **Brute force:** 10 or more failed logins from one IP on one account within 5 minutes.
2. **Password spraying:** one IP failing on 10 or more different accounts.
3. **Unusual login:** a successful login from a new IP address between 11pm and 6am.

## Results on the simulated data
![Analysis](login_analysis.png)

- The rules flagged all 139 planted events and none of the 4,000 normal logins.
- Rule 3 also flagged a successful login on `user07` right after a brute-force burst. This is the kind of event an analyst would investigate first, because it may mean an account was compromised.

## Limitations
- The attacks were planted by me and are much simpler than real ones, so the perfect result **does not show how the rules would perform on real systems**.
- Real logs would produce false alarms, for example from staff travelling, shared office IP addresses or forgotten passwords.
- The thresholds (10 attempts, 5 minutes, 11pm to 6am) were chosen by hand and would need tuning.

## How to reproduce
Open `login_anomaly_detector.ipynb` in Google Colab and run the cells in order.

## Tools
Python, pandas, matplotlib

## Author
Abubakar Sadiq Salihu

## Note
Completed as a guided project with AI assistance.
