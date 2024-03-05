# Rapid Resume Risk Analysis Worksheet
## Business Goals
ID | Business Goal | Description
--- | --- | ---
Bus-Rev | Generate revenue through advertisements | Non-intrusive advertisements, like banner ads along the bottom of the extension, will be used to generate revenue for DUCS
Bus-Mkt | Create a market among job applicants for Rapid Resume | Through minimal advertisements, mostly focusing on word of mouth and social media usage, grow a market for Rapid Resume among job applicants of all levels and experience. It should also work across different cultures and countries by having a large number of translations. The actual text of the program is minimal, so few words would actually have to be translated while reaching a drastically larger audience.
Bus-Val | Create a tool that job applicants will value in their application process | Create a product that achieves the goal of providing value for its users by increasing efficiency and being user friendly
Bus-Rep | Improve the reputation of DUCS | Create a valuable tool that will demonstrate commitment to quality in order to improve the reputation of DUCS

## Business Risks
ID | Business Risk | Description
--- | --- | ---
Bus-R-1 | The extension does not get approved by Chrome Web Store | The extension needs to be on Chrome Web Store to be easily installable. If not approved by Chrome Web Store, it would destroy the app's success. If not allowed on web store, it couldn't be used by any users without a much more involved install process. This would threaten the market, the business reputation, and the revenue. It would also hurt initial value in the difficulty to install.
Bus-R-2 | The extension doesn't work across OSes or Browsers | Having the extension work on all OSes and all browsers would mean the best and largest possible market. This would severely limit the user engagement and shrink the possible market. It would reduce the revenue as well as make DUCS' reputation seem like they cannot create a stable program, hurting reputation.
Bus-R-3 | The extension has poor translations to other languages | As the extension has minimal text, we want to it to be easily usable by people in many countries which drastically increased the market for minimal effort. Failing to do this or having a bad translation would hurt the market and thereby the revenue, and reduce the reputation of DUCS as a company that fails to support international audiences.
Bus-R-4 | The extension doesn't pass the tests that lets it have ads | Ad revenue will allow the extension to generate revenue. If ads are not allowed to be placed, our revenue goal is highly threatened and we would have to look at alternative services of generating revenue.

## Severity Legend
Code | Meaning
--- | ---
VH | Very High
H | High
M | Moderate
L | Low
VL | Very Low

## Business Risk Ratings
ID | Business Risk | Likelihood | Impact | Severity
--- | --- | --- | --- | ---
Bus-R-1 | The extension does not get approved by Chrome Web Store | VL | VH | L
Bus-R-2 | The extension doesn't work across OSes or Browsers | L | M | L
Bus-R-3 | The extension has poor translations to other languages | M | M | M
Bus-R-4 | The extension doesn't pass the tests that lets it have ads | L | VH | M
Bus-R-5 | The extension doesn't work effectively | M | VH | H

## Technical Risks
ID | Technical Risk | Likelihood
--- | --- | ---
Tech-R-1 | Limited experience developing Chrome Extension | VH
Tech-R-2 | No experience making PDF viewable through HTML | VH
Tech-R-3 | No experience writing parsing algorithms | VH
Tech-R-4 | Inadequate testing does not cover requirements | M
Tech-R-5 | Time for developers to work on project due to academic demands | VH
Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel) | M
Tech-R-7 | Limited experience with Google Ads and no experience with implementing into a Chrome Extension | VH

## Technical Risk Related to Business Goals
Business Goal | Business Risk | ID | Technical Risk
--- | --- | --- | ---
Generate revenue through advertisements | The extension doesn't pass the tests that lets it have ads | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | | Tech-R-7 | Limited experience with Google Ads and no experience with implementing into a Chrome Extension
Create a market among job applicants for Rapid Resume | The extension does not get approved by Chrome Web Store | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | The extension doesn't work across OSes or Browsers | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | The extension has poor translations to other languages | Tech-R-1 | Limited experience developing Chrome Extension
Create a tool that job applicants will value in their application process | The extension doesn't work across OSes or Browsers | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-3 | No experience writing parsing algorithms
| | | Tech-R-4 | Inadequate testing does not cover requirements
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | The extension doesn't work effectively | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-2 | No experience making PDF viewable through HTML
| | | Tech-R-3 | No experience writing parsing algorithms
| | | Tech-R-4 | Inadequate testing does not cover requirements
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
Improve the reputation of DUCS | The extension does not get approved by Chrome Web Store | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | The extension doesn't work across OSes or Browsers | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-2 | No experience making PDF viewable through HTML
| | | Tech-R-3 | No experience writing parsing algorithms
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)
| | The extension has poor translations to other languages | Tech-R-3 | No experience writing parsing algorithms
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | The extension doesn't work effectively | Tech-R-1 | Limited experience developing Chrome Extension
| | | Tech-R-2 | No experience making PDF viewable through HTML
| | | Tech-R-3 | No experience writing parsing algorithms
| | | Tech-R-4 | Inadequate testing does not cover requirements
| | | Tech-R-5 | Time for developers to work on project due to academic demands
| | | Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel)

## Technical Risk Severity
ID | Technical Risk | Bus-Rev | Bus-Mkt | Bus-Val | Bus-Rep
--- | --- | --- | --- | --- | ---
Tech-R-1 | Limited experience developing Chrome Extension | - | M | H | H |
Tech-R-2 | No experience making PDF viewable through HTML | - | - | H | H |
Tech-R-3 | No experience writing parsing algorithms | - | - | H | H |
Tech-R-4 | Inadequate testing does not cover requirements | - | - | H | H |
Tech-R-5 | Time for developers to work on project due to academic demands | M | L | H | H |
Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel) | M | L | H | H |
Tech-R-7 | Limited experience with Google Ads and no experience with implementing into a Chrome Extension | M | - | - | - |