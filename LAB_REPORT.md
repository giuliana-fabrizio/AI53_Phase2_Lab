# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL:
- Expected model version:
- Three class labels:
- First pushed commit SHA:

### Question 1 · Explanation

Answer: The model version identifies the specific trained model used by the API. The Git SHA uniquely identifies a specific commit, representing an exact snapshot of the project's files and code.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1:
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

```json
{
    "label": "angular_leaf_spot",
    "confidence": 0.5016346573829651,
    "model_version": "phase1-reference-v1"
}
```

### Question 2 · Explanation

Answer: /health checks whether the API service is running, while /ready also checks whether the machine learning model has been successfully loaded. The model version is included in predictions to ensure traceability and identify which specific model generated the result.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch:
- Local commit SHA:
- Local API test count:
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL:
- `tests` job status:
- `docker-build` job status:
- Container smoke result or first failed CI step:

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: needs: tests ensures that the docker-build job only runs after the tests job has completed successfully. This prevents building a Docker image if the API tests fail.

Checking the run on main after merging confirms that the integrated code on the main branch has been tested and that the CI pipeline works on the actual main branch.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: `3d69729b274db5f46173075ca2ec6c18bc4314ec`
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready`: `phase1-reference-v1`
- Smoke check result: PASS
- First error, if any: NONE
- Earlier Render attempt, if switching to local: NONE (Render was not attempted; local staging was selected)

### Question 4 · Explanation

Answer: No, I would not approve this deployment. Even if /health returns 200, an unexpected model version means that the deployment may be using the wrong model.

I would first check the deployed commit SHA and verify that the correct ONNX model artifact is included in the deployment. I would also check the /ready response to confirm that the expected model version is loaded.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | | | | | | |
| `SHIFTED` | | | | | | |

- Final full test count:

### Question 5 · Explanation

Answer: The CURRENT batch does not show data drift because its p-value (0.80796) is greater than the significance threshold (0.05). Its mean brightness (0.47574) is also very close to the reference mean (0.47244).

The SHIFTED batch shows significant data drift because its p-value (1.69e-17) is much smaller than the threshold (0.05). Its mean brightness (0.16466) is significantly lower than the reference mean (0.47244).

The Kolmogorov-Smirnov test compares the distributions of the input feature between the reference and current batches. A p-value below the threshold indicates a statistically significant difference between the distributions.

This experiment demonstrates that monitoring input data is important because changes in image brightness can affect the data distribution received by the model.

However, detecting data drift does not necessarily mean that model accuracy has decreased. Ground-truth labels are required to evaluate prediction accuracy and determine whether the model's performance has actually changed.

### Decision for CURRENT and SHIFTED

For the CURRENT batch, I would choose MONITOR because no significant data drift was detected (p-value = 0.80796). The brightness distribution remains similar to the reference data, so I would continue monitoring incoming images.

For the SHIFTED batch, I would choose REPAIR because significant brightness drift was detected (p-value = 1.69e-17). The images are much darker than the reference data. I would investigate the image acquisition conditions, particularly lighting and camera settings, and correct the issue before relying on these inputs.

I would not immediately retrain the model because the detected drift concerns image brightness and does not prove that model accuracy has decreased.

### Choosing between switching models and retraining

If recent labeled images show lower accuracy after a repair, I would first investigate the cause of the performance decrease and evaluate the available alternative model using the same labeled validation dataset.

If the alternative model performs better and meets the required performance criteria, I would switch to that model rather than immediately retraining.

Before approving the switch, I would verify the model version, run the API tests and smoke checks in staging, and confirm that predictions are correct.

If no available model meets the required performance criteria, I would consider retraining with representative, correctly labeled data and evaluate the new model before deployment.