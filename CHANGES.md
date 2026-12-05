# RFPM Final – v12 changes (1 Dec 2026)

Built on v11. Every irregularity in the 2026 rules that changes the score can now happen during the simulated Final. The penalty is applied to the score, the CRO announces it, and it shows on the results card.

1. New scenario "Irregularities and penalties during the Final": late reporting, an overtime shot, an allowable malfunction with a repeat series, a ready position violation, a coach in the Ammunition Area, two shots on the same target, a shot before the green light and a non-allowable malfunction.
2. New panel "⚠ Add an irregularity or penalty" (under the scenario list): choose the athlete, the series and the irregularity, and add as many as you want to any scenario. Each one can be removed with ✕. An irregularity is crossed out if the athlete was already out before that series.
3. Irregularities and penalties, with rule numbers:
   - Late reporting: −2 from the first hits, series 1 (6.17.1.3, 6.17.4 d)
   - Late shot after the 4 seconds: −1, marked OT (6.17.4 m)
   - Shot not fired in time: miss and −1, marked OT (6.17.4 m)
   - Two shots on the same target: second shot is a miss, −1 (6.17.4 m)
   - Shot after ATTENTION, before the green light: four remaining shots count, −1 (6.17.1.14 j)
   - Accidental shot before ATTENTION: not counted, series repeated, −1 from the repeated series (6.17.1.14 j, 8.8.2.3)
   - Ready position violation: −2, green card, no warning (6.17.4 n, 8.7.2, 8.7.3)
   - Non-allowable malfunction: −2, no repeat (6.17.4 o, 6.13.2.2)
   - Allowable malfunction: series repeated at once, 20 seconds to be ready, repeat score counts (6.17.4 o, 6.13.2.1)
   - Further malfunction, allowable: no repeat, the displayed hits count (6.17.4 o)
   - Unexpected zero: the Jury orders a new series, which counts instead of the original (6.17.1.8 b, c)
   - Extra shot: nullified, −2 (6.17.1.14 l, 8.8.2.1)
   - Dry firing outside the preparation time: −1 (6.17.1.14 e)
   - Coach helps with loading or touches ammunition: −2 first hits (6.17.4 p)
   - Verbal coaching at the firing point, repeated: −2 (6.12.5.5)
   - Protest not upheld: −2 (6.17.1.13 d)
   - False information to the Jury: −2 (6.12.6.1 c)
   - Disqualification (red card): results deleted, listed last as DSQ, and the others move up (6.17.4 n, 6.17.1.14 h, 6.12.6.2 c, 6.12.6.3)
4. CRO commands: the score report follows the 2026 sheet's pattern, "NAME – FOUR HITS. ONE OVERTIME SHOT. TOTAL THREE HITS". Other penalties use the same form, e.g. "READY POSITION VIOLATION. TWO HITS PENALTY. TOTAL TWO HITS". After a malfunction or complaint the CRO makes no announcement until it is resolved. The repeat series has its own READY … ATTENTION commands and report. A disqualified athlete is reported as "DISQUALIFIED". The same commands are used in the real-time CRO trainer.
5. Scores: penalised series appear in red on the full results card, with the deduction and the code (OT, RP, NAM, AM…). A "Penalties applied" list sits under the card, the scoreboard total is net of penalties, and DSQ appears as the rank. The hits shown under the targets on the field are the net hits with the deduction. No series score goes below zero (6.17.1.5).
6. The step text explains each irregularity in English and Arabic, and the rule numbers are added to the step's rule line.
7. Offline cache version raised to v12.0, so installed copies update automatically.

Note: apart from the overtime shot, the 2026 sheet gives no CRO wording for penalties, so the wording follows the sheet's overtime pattern.

# RFPM Final – v11 changes (29 Nov 2026)

Built on v10. Checked again against the ISSF 2026 "Commands and Announcements" sheet (25m Rapid Fire Pistol Men) and rule 6.17.4.

1. End of the Final: the CRO now gives one command, "UNLOAD … RESULTS ARE FINAL" (v10 had two separate commands). The quiz question and its explanation were updated to match.
2. No ranking announcement after each series: the Announcer pause now says "comments on notable scores and eliminations"; the ranking is shown on the scoreboard only.
3. Two voices: the CRO commands use a man's voice and the explanations a woman's voice, picked automatically and changeable in the two voice lists. If the device has only one voice (or both lists point to the same voice, or a voice has the wrong gender), the pitch is changed so the two still sound different (CRO lower, explanations higher). A note under the voice lists tells you which case applies, and warns when the device has no Arabic voice.
4. More voice names are recognised as man or woman (Google, Microsoft and Arabic voices).
5. "Brief explanation of the Final": the Announcer's full text from the 2026 sheet is now shown and spoken (English, or Arabic translation in Arabic mode). v10 only had a pause.
6. Ties for 8th to 5th place: lower Finals start number wins by default (sheet "Complete" tab). A new setting switches to "higher start number wins", because the sheet's Brief Explanation text says the opposite. The Brief Explanation text follows the setting.
7. Offline: the Google Fonts were removed and system fonts are used, so the app looks the same online and offline from the first start.
8. Credits now read "First design: Ahmed MURAD · Final version: Tarek SHARARA".
9. Offline cache version raised to v11.0, so installed copies update automatically.

# RFPM Final – v10 changes (29 Nov 2026)

Checked against the ISSF 2026 "Commands and Announcements" sheet (25m Rapid Fire Pistol Men) and rule 6.17.4.

1. FOR THE SIGHTING SERIES … LOAD now comes 15 seconds after END OF PREPARATION (was 2 seconds).
2. Sighting: the second pair (2 & 4, 6 & 8) is called READY 20 seconds after ATTENTION of the first pair, as in the sheet.
3. Athletes 5–8: the command now reads "FOR FINALISTS NO. 5, 6, 7 AND 8: TAKE YOUR POSITIONS" and comes 30 seconds after ATTENTION of 2 & 4.
4. New stage before series 1: "Brief explanation of the Final" by the Announcer. The first READY is 20 seconds before the Start Time and ATTENTION falls exactly on the Start Time.
5. Voice: "CRO" is spoken as three letters in both languages ("C. R. O." in English, "سي آر أو" in Arabic).
6. End of the Final: the command is now "UNLOAD" then "RESULTS ARE FINAL", as in the 2026 sheet (was "STOP … UNLOAD"). The quiz question was updated to match.
7. Shoot-off (tie for 4th place or a medal): after the Announcer's comment (max. 10 seconds) the CRO announces "THERE IS A TIE FOR THE LOWEST RANKING FINALIST TO BE ELIMINATED", then calls the tied finalists one by one by family name (lowest start number first). This is added to the steps, the rules summary and a new judging case, "Tie command" (AR/EN).
8. Offline cache version raised to v10.2, so installed copies update automatically.
