# Superhero Eye Colours (pandas Data Cleaning Checkpoint)

![Top 5 eye colours](images/top_eye_colors.png)

A short pandas data-cleaning assessment using the superhero dataset (734 characters). A fuller analysis of the same data is in [dsc-pandas-data-cleaning-lab](https://github.com/Love-Reen/dsc-pandas-data-cleaning-lab).

| Step | Result |
|---|---|
| Treat "-" placeholders as missing | `replace("-", np.nan)` |
| Keep only the relevant columns | name, eye colour, alignment (734 × 3) |
| Keep only "good" characters | 496 heroes |
| Drop heroes with no recorded eye colour | 378 heroes |
| Top 5 eye colours | blue (167), brown (86), green (51), red (19), white (12) |

**Notebook:** [`pandas_cleaning_checkpoint.ipynb`](pandas_cleaning_checkpoint.ipynb)

*Moringa School checkpoint (auto-graded with CodeGrade).*
