# Scoring a posting

A quick, honest fit score from 0 to 100. Its job is to decide whether the hour is worth spending, not to flatter.

## Method

1. **Start at 50.**
2. **Positive themes:** for each theme in *Profile › Scoring › Positive themes* that is central to the role (in the title, or in more than one requirement), add its weight. A theme mentioned once in passing gets half.
3. **Negative themes:** subtract each matching weight. A language requirement counts only if it appears in the body as required, not as "a plus".
4. **Must-haves:** list the posting's must-have requirements. For each one the skills record shows clear evidence of, +3; partial evidence, +1; no evidence, −4.
5. **Seniority:** −10 if the role is two or more levels above or below the user's last role.
6. **Clamp** to 0–100.

## Hard gates

Check *Profile › Hard gates* before anything else. A gate doesn't change the number; it stops the build until the user decides.

## Report it like this

```
Match: 68 / 100
+ model validation (+30), credit risk (+26), 4/6 must-haves evidenced
− marketing analytics component (−15), seniority one level up
Gate: none
Biggest risk: <one line>
Verdict: build / build with the gap up front / skip, and why
```

Below ~45, say so plainly and name a better use of the hour (a referral, a stronger posting).
