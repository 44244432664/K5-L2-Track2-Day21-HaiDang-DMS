# Final visual review

All 12 landmark overlays were inspected against original images. The selected face in each real image matches the package target. Topology and grouping passed the automatic checks. Position acceptance is visual and approximate; LaPa gold was not used. Far-side c1 points and sunglass-covered c2 eyes retain outside according to the lab visibility rule, with the known limitation that LaPa coordinate grading treats outside as incorrect.

Five synthetic c2/c3 nose clusters were corrected from the visible nose stroke. Twenty points were repositioned, twelve prior positions exceeded five pixels. Coordinates, previous positions and read-back status are in final_geometry_fixes.csv. Mask-covered nose points were already occluded; the initial visual interpretation of their status was corrected before changing any visibility.

State review used the exact frame list in visual_review_samples.json and contact sheets in work/final-review. c1 also has independent AI inspection of event transitions in ai_r2_provenance.md. c2 includes phone-present road gaze, down/other, outside118?125, uncertain right gaze, a29-frame phone-look interval, short blink and ambiguous-target interval. c3 includes a15-frame closure, mask70?99 and349?381, blur127?135, hand164?177, sunglasses217?246, and yawn282?311. Reviewed state and event labels agree with these sampled visual observations.

Remaining alerts are terminal c1 pending event, c1r inner-mouth visibility and c3 hand-covered eye visibility. Their accepted dispositions remain in review_log.csv. No unresolved reviewed flag remains.

The QC release decision concerns the declared reviewed sample and structural coverage. It does not certify every frame or landmark against gold. The chosen sample emphasizes transitions and previously flagged points, and the reviewer is AI. Real-face precision and visually ambiguous contours remain limitations to disclose in the submission report.
