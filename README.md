# SIEM-Alert-Investigation

## Objective

Investigate a SIEM-generated alert and determine whether it is a true positive or a false positive. (in TryHackMe SOC Level 1 Learning Path)

## Scenario

A SIEM alert was triggered for multiple failed login attempts followed by a successful login.

## Tools Used
- SIEM dashboard (conceptual lab environment)
- TryHackMe SOC Level 1 training
- Log correlation techniques

## Investigation Process

1. Reviewed timeline of events.
2. Identified 8 failed login attempts within 3 minutes.
3. Confirmed successful login immediately after.
4. Checked source IP reputation.
5. Compared IP address to the known user login history.

## Analysis

- Login originated from an unfamiliar geographic location.
- Number of failed attempts exceeded normal user behavior.
- Successful login occurred shortly after repeated failures.

## Outcome

This activity was classified as a True Positive due to:
- Suspicious login pattern
- Unusual IP address
- Brute force behavior indicators

## Response Actions

- Escalated to Tier 2
- Recommended password reset
- Suggested enabling MFA

## Conclusion

This investigation demonstrates the importance of contextual analysis when reviewing SIEM alerts. Correlation of failed attempts followed by success is a strong indicator of credential compromise.
