# Heart Disease Prediction - Input Guide

## ✅ Your Dataset is CORRECT!

Your `heart.csv` file contains the **UCI Heart Disease Dataset** which is exactly what the model expects. You can use this dataset to train your model.

## 📋 How to Fill the Prediction Form

### Field-by-Field Guide:

1. **Age** (Number)
   - Range: 29-77 years (from your dataset)
   - Example: `63`

2. **Sex** (Dropdown)
   - `1` = Male
   - `0` = Female
   - Example: Select "Male" (value: 1)

3. **Chest Pain Type** (Dropdown)
   - `0` = Typical Angina
   - `1` = Atypical Angina
   - `2` = Non-anginal Pain
   - `3` = Asymptomatic
   - Example: Select "Atypical Angina" (value: 1)

4. **Resting Blood Pressure** (Number)
   - Range: 94-200 mm Hg
   - Example: `145`

5. **Serum Cholesterol** (Number)
   - Range: 126-564 mg/dl
   - Example: `233`

6. **Fasting Blood Sugar** (Dropdown)
   - `1` = > 120 mg/dl (True)
   - `0` = ≤ 120 mg/dl (False)
   - Example: Select "> 120 mg/dl" (value: 1)

7. **Resting ECG** (Dropdown)
   - `0` = Normal
   - `1` = ST-T Wave Abnormality
   - `2` = Left Ventricular Hypertrophy
   - Example: Select "Normal" (value: 0)

8. **Max Heart Rate** (Number)
   - Range: 71-202 bpm
   - Example: `150`

9. **Exercise Induced Angina** (Dropdown)
   - `1` = Yes
   - `0` = No
   - Example: Select "No" (value: 0)

10. **ST Depression** (Number with decimal)
    - Range: 0.0-6.2
    - Example: `2.3`

11. **Slope** (Dropdown)
    - `0` = Upsloping
    - `1` = Flat
    - `2` = Downsloping
    - Example: Select "Upsloping" (value: 0)

12. **Number of Major Vessels** (Number)
    - Range: 0-3
    - Example: `0`

13. **Thalassemia** (Dropdown)
    - `0` = Normal
    - `1` = Fixed Defect
    - `2` = Reversible Defect
    - Example: Select "Normal" (value: 0)

## 🧪 Test Cases from Your Dataset

### Test Case 1: High Risk (Heart Disease Detected)
```
Age: 63
Sex: Male (1)
Chest Pain Type: Atypical Angina (1)
Resting BP: 145
Cholesterol: 233
Fasting Blood Sugar: > 120 mg/dl (1)
Resting ECG: Normal (0)
Max Heart Rate: 150
Exercise Angina: No (0)
ST Depression: 2.3
Slope: Upsloping (0)
Major Vessels: 0
Thalassemia: Normal (0)
```
**Expected Result:** High Risk / Heart Disease Detected

### Test Case 2: Low Risk (No Heart Disease)
```
Age: 44
Sex: Male (1)
Chest Pain Type: Atypical Angina (1)
Resting BP: 120
Cholesterol: 263
Fasting Blood Sugar: ≤ 120 mg/dl (0)
Resting ECG: ST-T Wave Abnormality (1)
Max Heart Rate: 173
Exercise Angina: No (0)
ST Depression: 0.0
Slope: Downsloping (2)
Major Vessels: 0
Thalassemia: Reversible Defect (2)
```
**Expected Result:** Low Risk / No Heart Disease

## 📝 Quick Reference

| Field | Type | Range/Options |
|-------|------|---------------|
| Age | Number | 29-77 |
| Sex | Dropdown | Male (1), Female (0) |
| Chest Pain | Dropdown | 0-3 (see above) |
| Resting BP | Number | 94-200 mm Hg |
| Cholesterol | Number | 126-564 mg/dl |
| FBS | Dropdown | >120 (1), ≤120 (0) |
| Resting ECG | Dropdown | 0-2 (see above) |
| Max Heart Rate | Number | 71-202 bpm |
| Exercise Angina | Dropdown | Yes (1), No (0) |
| ST Depression | Decimal | 0.0-6.2 |
| Slope | Dropdown | 0-2 (see above) |
| Major Vessels | Number | 0-3 |
| Thalassemia | Dropdown | 0-2 (see above) |

## ✅ Your Dataset Status

- ✅ **Correct Format**: UCI Heart Disease Dataset
- ✅ **Correct Columns**: All 13 features + target
- ✅ **Ready to Use**: Can train model with `python train.py`
- ✅ **Compatible**: Works with your prediction form

## 🚀 Next Steps

1. **Train the Model** (if not already done):
   ```bash
   python train.py
   ```

2. **Start the Application**:
   ```bash
   python app.py
   ```

3. **Test with Sample Values**:
   - Use the test cases above
   - Or use any row from your heart.csv file

Your dataset is perfect for this project! 🎉

