# Task 2 – Compatibility Testing Report

| Test Case ID | Browser/Device       | Issue      | Description                              | Suggested Fix                  |
|--------------|----------------------|------------|------------------------------------------|--------------------------------|
| TC01         | Chrome / Desktop     | ✅ No Issue| Website layout looks fine                | N/A                            |
| TC02         | Chrome / Mobile View | ❌ Minor   | Header overlaps with logo on small screens | Use responsive CSS flex-wrap |
| TC03         | Edge / Desktop       | ✅ No Issue| Fully functional                         | N/A                            |
| TC04         | Edge / Mobile View   | ❌ Minor   | Menu icon not clickable on some views    | Adjust media query range       |



| Test Case ID | Browser | Steps to Reproduce         | Expected Result            | Actual Result                              | Status | Screenshot                         |
| ------------ | ------- | -------------------------- | -------------------------- | ------------------------------------------ | ------ | ---------------------------------- |
| TC\_005      | Edge    | Click "About Us" in Navbar | Video should load properly | Media failed to load – Error message shown | ❌ Fail | \[Edge\_Media\_Loading\_Error.png] |
