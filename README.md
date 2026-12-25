# Can a Computer Spot a Sign of Glaucoma in an Eye Photo?

A small beginner project by **Muhammad Uzair Abdul Rauf Kapadia**
Biomedical Engineering graduate, Salim Habib University, Karachi

## Why I made this

When I was 14, my father began to lose his sight. For about ten years, my family took him from one hospital to another. When we finally got a clear answer, it was glaucoma. It had already damaged the nerve of his eye, and his sight was gone forever.

Doctors can see where this nerve leaves the eye in a photo of the back of the eye. So I asked a simple question.

**Can a computer learn to measure this sign of glaucoma from a photo?**

This project cannot tell me if my father's sight could have been saved. I made it to learn how such a tool works, and where it goes wrong.

## What does the computer look for?

Think of a plate with a small bowl in the middle.

- **The plate is the optic disc.** It is the round place where the nerve leaves the eye.
- **The bowl is the cup.** It is the paler hollow in the middle of the disc.

In glaucoma, the bowl often grows and fills more of the plate. Doctors compare the two with one number.

> **Cup-to-disc ratio = height of the cup ÷ height of the disc**

![Drawing of a small cup and a large cup inside the optic disc](figure_cup_and_disc.png)

*This is a simple drawing, not a real eye photo.*

For example, 0.3 means a small cup, and 0.8 means a large cup. A larger number can be a warning sign.

## The photos I used

I used 485 eye photos from a free research collection called RIM-ONE DL. They come from three hospitals in Spain. An eye expert had already drawn the disc and the cup on every photo.

- **311 photos from one hospital** were used to teach the computer.
- **174 photos from two other hospitals** were used only for the final test.

I did this because a useful tool must also work in a hospital it has never seen.

Here are four of the photos. The top row is the photo, and the bottom row shows the expert's drawing.

![Two healthy eyes and two glaucoma eyes with the expert's drawing](figure_examples.png)

*Green = disc, blue = cup. In the two glaucoma eyes on the right, the cup fills more of the disc. The eye photos on this page are from RIM-ONE DL and are shown with the authors' permission.*

Before using any AI, I looked at the expert's cup-to-disc ratio for all 311 eyes from the first hospital.

![Expert cup-to-disc ratio for healthy and glaucoma eyes](figure_expert_ratio.png)

*The average was 0.35 in healthy eyes and 0.71 in glaucoma eyes. The two colours overlap in the middle, so this number alone cannot decide for every person.*

The full set of photos is not on this page. You can get it from the [official page](https://github.com/miag-ull/rim-one-dl).

## What I did

1. I matched each photo with the expert's drawing.
2. I made all the photos the same size.
3. I showed the computer the photos with the expert's drawings, so it could learn to draw the disc and the cup by itself. (The model is a small U-Net, a type of AI made for outlining things in medical images.)
4. I tested it one time on the two new hospitals. I did not change it after seeing the results.
5. I measured the cup-to-disc ratio from the computer's drawings and compared it with the expert's.

Of the 311 teaching photos, 249 were used to learn and 62 were used to check the learning. These graphs show how the computer improved.

![Learning graphs for the disc and the cup](figure_training.png)

*Left: the mistakes went down. Right: the drawings got closer to the expert's. An epoch is one full round through the learning photos. I trained for 80 rounds.*

## What happened

**1. How well did the computer draw?** A score of 1 means its drawing is the same as the expert's. (This is called the Dice score.)

| Part | Score | In simple words |
|---|---|---|
| Disc | 0.937 | Very close to the expert |
| Cup | 0.769 | Fair. The cup is harder because its edge is not clear. |

Here are three of my real test results, the best, the middle and the worst cup drawing.

![The expert's outlines and the computer's outlines for three test eyes](figure_my_results.png)

*Solid lines are the expert's drawing (green = disc, blue = cup). Dashed lines are the computer's drawing (yellow = disc, red = cup). In the worst one, the computer found no cup at all.*

**2. How close was the ratio?** On average, the computer's number was 0.082 away from the expert's number.

**3. Could the ratio tell glaucoma eyes from healthy eyes?** I marked an eye as "possible glaucoma" when its ratio was above about 0.53. I chose this limit using only the first hospital.

| Ratio measured by | Glaucoma eyes found | Healthy eyes wrongly marked | Overall score (AUC, 1 is perfect) |
|---|---|---|---|
| The expert | 51 of 56 | 20 of 118 | 0.926 |
| The computer | 51 of 56 | 42 of 118 | 0.893 |

![The computer's number against the expert's number for each eye](figure_cdr_ai_vs_expert.png)

*Each dot is one eye. Dots on the dashed line mean the computer and the expert agree.*

## What I learned

- **Good news:** the computer's ratio found as many glaucoma eyes as the expert's ratio.
- **Bad news:** it wrongly marked about twice as many healthy eyes. In real life, this would worry many healthy people.
- **Why?** In about half of these extra mistakes, the computer drew the cup clearly too big. The others were close to the limit, where a small difference changes the answer.
- **It did not work equally well on all photos.** In one group of healthy eyes from the new hospitals, it made many more mistakes than in the other group.
- **One number is not enough.** Even the expert's ratio missed 5 glaucoma eyes.

## What this project cannot do

- It is a learning project. **It is not a medical test.**
- It learned from a small number of photos from only one hospital.
- In 17 of the 174 test eyes, its drawing of the cup was poor. In one of them, it found no cup at all.
- Only one expert drew each photo. Another expert might draw the cup a little differently.
- The photos were already cropped around the disc. A full eye photo would be harder.

## What I want to learn next

- How to teach a computer when only a few photos have expert drawings.
- How to make it work well in new hospitals.
- How to make it say "I am not sure", so that a doctor can check that eye.
- How to use eye photos together with other patient information.

## How to run it

1. Open the notebook (the `.ipynb` file) in Google Colab.
2. Click **Runtime → Change runtime type → T4 GPU**.
3. Click **Runtime → Run all**. The photos download by themselves from the official links.

Your numbers may be a little different, because training changes slightly each time.

**Tools:** Python, TensorFlow/Keras, NumPy, pandas, scikit-learn, SciPy, Matplotlib, Google Colab

## Where the photos come from

Fumero Batista, F. J. et al. (2020). RIM-ONE DL: A Unified Retinal Image Database for Assessing Glaucoma Using Deep Learning. *Image Analysis & Stereology*, 39(3), 161–167. https://doi.org/10.5566/ias.2346
