# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** https://snapinventory-edylfwwxneyntgb4sifw.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   At a confidence threshold of 0.35, the system detected 10 objects across 5 categories, whereas at 0.40, it detected only 3 objects across 3 categories. The books, keyboard, extra chairs, and additional TV disappeared because their confidence scores were lower.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The function responsible for this is called filter_predictions. It compares the confidence score of each detection with the selected threshold and keeps only those that meet or exceed it.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   If the threshold is too low, extra or false detections may be counted. However, if it is too high, some real objects may be missed, resulting in lower counts.
