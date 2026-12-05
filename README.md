# Who Am I Online?

### An Interactive Exploration of Digital Identity, Datafication and Algorithmic Representation

**COMM2754 – Assessment 2: Critical Programming Project**

**Live Website:**  
https://yunge424.github.io/who-am-i-online/

**GitHub Repository:**  
https://github.com/yunge424/who-am-i-online

---

## 1. Project Overview

Who Am I Online? is an interactive, browser-based creative coding project that critically explores the construction of digital identity through datafication, algorithmic classification and visual representation.

Digital platforms increasingly transform everyday social activities into measurable data. However, these processes involve decisions about what information is collected, how it is categorised and how it is interpreted (Kitchin, 2014; van Dijck, 2014).

The project invites users to answer five questions about their online behaviours, privacy preferences and approaches to self-expression.

Their responses are transformed into four numerical identity dimensions and visualised as animated generative portraits using JavaScript and the HTML5 Canvas API.

Users can experiment with three different algorithmic scoring systems while keeping their original questionnaire responses unchanged. They can also manually adjust their assigned identity scores and compare alternative representations of themselves.

Cheney-Lippold (2011) examines how algorithmic systems infer identity categories from online behaviour. Drawing on this theoretical perspective, the project questions whether computational representations can adequately capture the complexity of human identity.

Rather than presenting algorithmic classification as an objective description of individuals, the project exposes the subjective assumptions embedded within computational systems.

The experience is designed as a critical and artistic experiment rather than a scientific personality test.

Its central message is:

**You are more than your data.**

---

## 2. Research Question

The central research question is:

**How do different algorithmic priorities influence the construction and representation of digital identity?**

The project also explores the following questions:

- How are complex online behaviours transformed into numerical data?
- Who determines which aspects of digital identity are measured?
- How can different scoring rules produce different representations of the same individual?
- To what extent can users challenge algorithmically constructed identities?
- What are the limitations of representing human identity through computational classification?
- How can creative coding encourage critical awareness of algorithmic systems?

---

## 3. Project Aims

The project aims to:

- Explore the relationship between digital identity and datafication.
- Demonstrate the subjective nature of algorithmic classification.
- Visualise abstract identity data through creative coding.
- Compare different algorithmic approaches using identical input data.
- Make algorithmic scoring rules visible and understandable.
- Encourage users to question computational representations of identity.
- Explore user agency through interactive counter-profiling.
- Connect practical programming with critical digital media theory.
- Investigate how visual design influences the interpretation of numerical identity profiles.

---

## 4. Main Features

### 4.1 Interactive Questionnaire

Users answer five questions concerning:

1. Social media usage.
2. Online self-expression.
3. Privacy preferences.
4. Personal information sharing.
5. Platform categorisation and personalisation.

Each selected answer contributes to the user's algorithmic identity profile.

Users can return to the previous question before completing the questionnaire.

The questionnaire provides a simplified dataset through which the project explores computational classification.

Although the questionnaire captures selected aspects of online self-presentation, it cannot represent the full complexity of an individual's social identity.

This limitation relates to Goffman's (1959) understanding of self-presentation as dependent on social context.

### 4.2 Four Identity Dimensions

The questionnaire generates four numerical identity dimensions.

| Dimension | Conceptual Meaning | Visual Representation |
| --- | --- | --- |
| Visibility | Public visibility and online presence | Particle brightness and opacity |
| Expression | Online self-expression | Particle quantity and density |
| Privacy | Preferences concerning privacy and disclosure | Visual masking and concealment |
| Interaction | Participation and online engagement | Particle movement speed |

Each dimension begins with a baseline score of 50.

Final scores are constrained to a range of 0–100.

These dimensions are subjective artistic constructions rather than scientifically validated measurements.

The selection of four measurable categories demonstrates how datafication simplifies complex social practices into computationally manageable information (Kitchin, 2014).

### 4.3 Generative Digital Portraits

The identity scores are translated into animated particle portraits through JavaScript and the Canvas API.

Each portrait is generated programmatically rather than selected from a collection of pre-existing images.

The visual properties of each portrait respond to changes in the numerical identity dimensions.

This process demonstrates how abstract data can be transformed into visual representations of individuals.

The portraits are not intended to reproduce physical appearances or reveal psychological characteristics.

Instead, they represent the interpretation of selected behavioural information through computational rules.

### 4.4 Original and Experimental Portraits

The results page presents two portraits.

**Original Portrait**

Represents the user's baseline identity profile calculated using the Balanced Algorithm.

Its identity parameters remain unchanged throughout the experiment.

**Experimental Portrait**

Responds to different algorithmic scoring modes and manual adjustments.

The side-by-side comparison allows users to observe how different computational decisions can produce different representations of the same individual.

This feature relates to Cheney-Lippold's (2011) discussion of algorithmically inferred identities.

### 4.5 Algorithm Experiment

The project provides three hypothetical algorithmic scoring modes.

#### Balanced Algorithm

The Balanced Algorithm applies the original scoring rules with equal weighting across all four dimensions.

It provides a baseline against which alternative algorithmic representations can be compared.

#### Engagement-focused Algorithm

This mode amplifies the effects of answers associated with visibility, expression and interaction while reducing the influence of privacy-related answers.

It illustrates how an engagement-oriented system might interpret behavioural information differently.

#### Privacy-focused Algorithm

This mode amplifies the effects of privacy-related answers while reducing the influence of public visibility and interaction.

It demonstrates an alternative set of computational priorities.

Importantly, the user's original questionnaire responses remain unchanged when switching between these modes.

The experiment therefore isolates the influence of scoring weights on the resulting representation.

The three modes are hypothetical educational models. They do not reproduce the actual algorithms of commercial social media platforms.

This design is informed by van Dijck's (2013) examination of the technological, cultural and economic structures of social media platforms.

### 4.6 Live Score Comparison

The project displays the original and experimental identity scores using comparative visual bars.

Users can examine:

- Original identity scores.
- Experimental identity scores.
- Numerical differences between the profiles.
- The number of dimensions affected by a change.
- The total absolute difference between profiles.
- The effects of score limits on the final representation.

This comparison makes changes in algorithmic classification visible and measurable.

### 4.7 Manual Identity Adjustments

Four interactive sliders allow users to manually adjust their experimental identity scores.

Changes affect the experimental portrait while the original portrait retains its initial identity parameters.

This feature explores the relationship between algorithmic classification and individual agency.

Changing the algorithm and manually adjusting the output are treated as two distinct processes:

- Algorithm selection changes how the original answers are interpreted.
- Manual adjustment directly changes the resulting identity scores.

The interaction invites users to consider the difference between their preferred self-presentation and a representation assigned by a computational system.

### 4.8 Reset Functions

The project includes two reset controls.

**Reset Manual Adjustments**

Restores the calculated scores of the currently selected algorithm.

**Reset Algorithm**

Returns the experimental profile to the original Balanced Algorithm.

These features allow users to repeat comparisons without completing the questionnaire again.

### 4.9 Algorithm Transparency

The project exposes its internal scoring logic.

Users can inspect:

- Their five original questionnaire answers.
- The base scoring rules associated with each answer.
- The weights used by the selected algorithm.
- Weighted answer effects.
- Complete score calculations.
- Final algorithmic scores.
- Manual output adjustments.
- All available answer-to-score rules.

Bucher (2017) explores how people experience and develop understandings of algorithmic systems.

By exposing its computational rules, the project aims to encourage users to develop a more critical understanding of algorithmic representation.

### 4.10 PNG Export

Users can download their generated portraits as PNG images.

This feature allows the visual outcomes of the experiment to exist beyond the immediate website experience.

The downloaded image represents a snapshot of the generative portrait.

---

## 5. Technical Implementation

### 5.1 Technologies Used

| Technology | Purpose |
| --- | --- |
| HTML5 | Website structure and content |
| CSS3 | Visual design and responsive layout |
| JavaScript | Questionnaire logic, scoring algorithms and interactive controls |
| HTML5 Canvas API | Procedural portrait generation |
| requestAnimationFrame | Browser-based animation |
| DOM API | Dynamic interface generation and updates |
| GitHub | Source code management |
| GitHub Pages | Website deployment and hosting |

The application operates on the client side.

It does not require a backend application, database or machine-learning model.

### 5.2 Project Structure

    who-am-i-online/
    ├── index.html
    ├── portrait.js
    └── README.md

#### index.html

Contains:

- Website interface and responsive styling.
- Questionnaire data and answer rules.
- Application state management.
- Weighted identity calculation.
- Algorithm mode selection.
- Comparative score visualisation.
- Interactive sliders and reset controls.
- Algorithm transparency explanations.
- Critical reflection and academic context.

#### portrait.js

Responsible for:

- Canvas rendering.
- Procedural particle generation.
- Portrait animation.
- Visual parameter updates.
- PNG image export.
- Animation lifecycle management.

#### README.md

Documents the project aims, technical implementation, conceptual framework, ethical considerations and limitations.

### 5.3 Application Workflow

    User answers five questions
                |
                v
    Questionnaire responses stored
    in temporary browser memory
                |
                v
    Rule-based scoring algorithm
                |
                v
    Four numerical identity dimensions
                |
                v
    Original and experimental portraits
                |
                v
    Algorithm selection or manual adjustment
                |
                v
    Updated scores and visual representation
                |
                v
    Comparison and critical reflection

### 5.4 Application State Management

The application maintains separate representations of:

- Original questionnaire responses.
- Original identity scores.
- Current algorithm selection.
- Experimental identity scores.
- Manual adjustment status.

This separation allows users to experiment with different scoring rules without changing their original responses.

It also ensures that the original identity parameters remain independent from the experimental profile.

### 5.5 Dynamic Interface Updates

A shared update function coordinates changes across:

- Experimental portrait parameters.
- Algorithm selection buttons.
- Identity score bars.
- Numerical comparison values.
- Slider positions.
- Algorithm weight tables.
- Individual answer calculations.
- Manual adjustment indicators.

This approach is intended to maintain consistency between the computational model and its visual representation.

---

## 6. How the Algorithm Works

### 6.1 Baseline Scoring

Each identity dimension begins with a score of 50.

Every selected answer adds or subtracts predetermined values from one or more dimensions.

For example:

- Sharing personal experiences increases Visibility.
- Written posts increase Expression.
- Strong privacy preferences increase Privacy.
- Communicating with friends increases Interaction.

These relationships are explicitly defined in the questionnaire's scoring rules.

The scoring system demonstrates how qualitative information can be transformed into numerical classifications.

### 6.2 Algorithm Weighting

The three algorithm modes use different numerical weights.

| Dimension | Balanced | Engagement-focused | Privacy-focused |
| --- | --- | --- | --- |
| Visibility | 1.0 | 1.5 | 0.6 |
| Expression | 1.0 | 1.4 | 0.8 |
| Privacy | 1.0 | 0.6 | 1.8 |
| Interaction | 1.0 | 1.8 | 0.7 |

The weights amplify or reduce the effects of questionnaire responses.

A larger weight does not necessarily produce a higher score because negative answer effects are also amplified.

### 6.3 Calculation Formula

For each identity dimension:

    Raw score = 50 + sum of weighted answer effects

Each weighted answer effect is calculated as:

    Weighted effect = Base answer effect × Algorithm weight

The raw score is rounded and constrained to the range 0–100.

    Final score = max(0, min(100, round(raw score)))

### 6.4 Illustrative Calculation

Consider the answer "Sharing my life", which has a base Visibility effect of +25.

If no other answers affect Visibility, the three algorithms would produce the following results:

| Algorithm | Calculation | Final Visibility Score |
| --- | --- | --- |
| Balanced | 50 + (25 × 1.0) | 75 |
| Engagement-focused | 50 + (25 × 1.5) | 88 |
| Privacy-focused | 50 + (25 × 0.6) | 65 |

This simplified example illustrates how identical behavioural information can produce different numerical representations when computational priorities change.

Actual questionnaire results combine the effects of all five answers.

### 6.5 Rationale for the Scoring Design

The four dimensions were selected to represent different aspects of online participation, self-presentation and information disclosure.

The scoring system intentionally simplifies these concepts to make the classification process visible and interactive.

The baseline value of 50 provides a consistent numerical starting point for the experiment.

However, this starting point is itself a design assumption.

Similarly, the specific answer effects and algorithm weights are illustrative parameters rather than values derived from empirical research.

Their purpose is to expose the consequences of computational design decisions.

Cheney-Lippold (2011) provides a relevant theoretical framework for questioning how computational systems construct identity categories.

The project's scoring system applies this critical question through a simplified, interactive experiment.

### 6.6 Score Boundaries

Scores are restricted to a range of 0–100 to maintain consistent visual parameters.

However, different raw scores can produce identical final values when they exceed these boundaries.

For example:

    Raw score A = 110
    Raw score B = 125

Both produce a final score of 100.

This limitation illustrates how computational constraints can conceal differences in underlying data.

The comparison interface identifies affected dimensions so that users can consider this limitation.

---

## 7. Visual Design

The website uses a dark background, purple accents and animated particles to establish a visual connection with digital environments.

The abstract portrait avoids presenting identity through realistic facial characteristics.

Instead, visual properties such as brightness, density, movement and concealment communicate the transformation of behavioural data into computational representation.

The side-by-side layout supports direct comparison between the original and experimental identity profiles.

Visual design is therefore not simply decorative. It forms part of the project's critical argument.

The portraits encourage users to consider how numerical information becomes meaningful through visual interpretation.

However, the mappings between identity scores and visual properties are subjective design decisions.

A brighter, denser or more active portrait does not represent a better or more valuable person.

---

## 8. Critical Design Approach

### 8.1 Datafication and Reduction

Datafication involves transforming aspects of social life into quantifiable and processable information (Kitchin, 2014; van Dijck, 2014).

In this project, five qualitative questionnaire responses are converted into four numerical identity dimensions.

Although this makes identity easier to calculate and visualise, it also removes context, ambiguity and individual experience.

The scoring system deliberately exposes this reduction by allowing users to inspect the rules through which their responses become numerical data.

The project therefore questions the assumption that complex identities can be adequately understood through numerical classification.

### 8.2 Algorithmic Identity and Subjectivity

Cheney-Lippold (2011) examines how algorithmic systems infer identity categories from users' online behaviours.

This concept is directly connected to the project's central experiment.

The same questionnaire responses can generate different identity profiles when the algorithmic weights change.

The three algorithm modes demonstrate that computational representations are influenced by the assumptions and priorities of system designers rather than solely by individual behaviour.

The resulting profile should therefore be understood as a constructed representation rather than an objective discovery of identity.

### 8.3 Platform Logic and Algorithmic Power

Social media platforms organise connectivity through technological, cultural and economic processes (van Dijck, 2013).

Furthermore, Noble (2018) challenges the assumption that computational systems are inherently neutral.

The engagement-focused and privacy-focused algorithms illustrate how different design priorities can influence the representation of an individual.

These hypothetical models do not reproduce commercial platform algorithms or simulate the specific inequalities examined by Noble.

Instead, they expose the broader issue of subjectivity in computational classification.

The ability to determine categories and assign numerical weights represents a form of design power.

### 8.4 Self-Presentation and User Agency

Goffman (1959) examines how individuals manage impressions and present themselves in different social contexts.

The project's manual adjustment controls explore the distinction between an identity assigned by a computational system and a representation selected by the individual.

By adjusting the experimental portrait, users are invited to question whether an algorithmically constructed profile reflects their preferred self-presentation.

However, the ability to modify an identity profile within this artwork does not necessarily reflect the opportunities available to users on commercial digital platforms.

The interaction instead provides a simplified environment in which the concept of user agency can be explored.

### 8.5 Algorithmic Transparency

Bucher (2017) explores how users experience and imagine algorithmic systems despite their often invisible operation.

The project's transparency interface makes its scoring rules, numerical weights and calculations visible.

By allowing users to inspect and experiment with these rules, the project aims to encourage critical reflection on how algorithmic systems operate.

However, transparency does not automatically guarantee fairness, accuracy or accountability.

A system may reveal its rules while continuing to rely on problematic categories or assumptions.

### 8.6 Data Privacy and Ethics

Van Dijck (2014) critically examines the assumptions underlying datafication and the trust placed in institutions that process personal data.

In response to these concerns, the project is designed to process questionnaire responses locally within the user's browser.

The application avoids server-side collection of questionnaire responses and does not require personal identifiers or user registration.

This design choice connects the project's technical implementation with its critical examination of data collection and individual agency.

---

## 9. Academic Framework

### 9.1 Erving Goffman (1959) — Self-Presentation

Goffman's work examines how individuals manage impressions and present themselves within different social contexts.

Although his theory predates social media, it provides a useful framework for exploring online self-presentation.

Digital environments allow users to selectively communicate aspects of their identities.

The project's questionnaire captures a limited selection of these practices.

The manual adjustment feature explores the distinction between self-presentation and a profile assigned by a computational system.

**Connection to the project:**

- Online self-expression.
- Questionnaire design.
- Manual identity adjustments.
- User-selected representations.

### 9.2 John Cheney-Lippold (2011) — Algorithmic Identity

Cheney-Lippold examines how computational systems infer identity categories through the analysis of online behaviour.

This theoretical perspective is particularly relevant to the project's transformation of questionnaire responses into numerical identity profiles.

The comparison between original and experimental portraits illustrates how algorithmic identity can depend on the rules through which behavioural information is interpreted.

**Connection to the project:**

- Algorithmic classification.
- Four identity dimensions.
- Weighted scoring systems.
- Original and experimental portraits.

### 9.3 José van Dijck (2013) — Platform Culture

Van Dijck examines how social media platforms organise connectivity through technological, cultural and economic processes.

This framework helps contextualise the relationship between individual online behaviour and platform structures.

The alternative algorithmic modes illustrate how different system priorities can influence the interpretation of behavioural information.

The project does not claim to reconstruct the internal algorithms of commercial platforms.

Instead, it uses hypothetical scoring systems to encourage reflection on platform logic.

**Connection to the project:**

- Balanced Algorithm.
- Engagement-focused Algorithm.
- Privacy-focused Algorithm.
- Competing computational priorities.

### 9.4 Rob Kitchin (2014) — Datafication

Kitchin critically examines data infrastructures and the wider consequences of data-driven practices.

This perspective informs the project's transformation of qualitative questionnaire responses into numerical identity profiles.

The conversion of human behaviour into data involves decisions about what can be measured and how it should be interpreted.

The project exposes these decisions through its scoring rules and calculation explanations.

Its generative portraits make the process of abstraction and reduction visually apparent.

**Connection to the project:**

- Numerical identity scores.
- Data reduction.
- Answer-to-score rules.
- Generative visualisation.

### 9.5 José van Dijck (2014) — Datafication and Dataveillance

Van Dijck critically examines the assumptions and ideologies associated with transforming social practices into data.

The project's four identity dimensions illustrate how complex personal experiences can be reduced to measurable categories.

Its local data processing approach also encourages reflection on privacy and institutional control over personal information.

**Connection to the project:**

- Local browser-based data processing.
- Privacy-focused Algorithm.
- Ethical considerations.
- Limitations of numerical classification.

### 9.6 Taina Bucher (2017) — Algorithmic Imaginary

Bucher explores how people experience, imagine and develop understandings of algorithmic systems.

The project's interactive algorithm controls make a simplified computational process available for direct experimentation.

By comparing different scoring systems, users can examine how design decisions influence their digital representations.

This feature is intended to encourage algorithmic awareness, although its effectiveness would require further user evaluation.

**Connection to the project:**

- Interactive algorithm selection.
- Algorithm transparency.
- Real-time visual comparison.
- Critical user reflection.

### 9.7 Safiya Umoja Noble (2018) — Algorithmic Power

Noble challenges the assumption that computational systems are inherently neutral.

Her research demonstrates how search engines can reproduce racialised and gendered inequalities.

This project draws on the broader critical question of how values and assumptions become embedded in technological systems.

The adjustable algorithm weights offer a simplified demonstration of the influence of computational design decisions.

However, the project does not simulate racial or gender discrimination, nor does it reproduce the search systems examined by Noble.

**Connection to the project:**

- Algorithmic subjectivity.
- Design assumptions.
- Computational classification.
- Critical examination of algorithmic neutrality.

---

## 10. Relationship Between Theory and Programming

The project's technical features are connected to its academic framework.

| Programming Feature | Critical Concept | Academic Reference |
| --- | --- | --- |
| Interactive questionnaire | Self-presentation | Goffman (1959) |
| Identity scoring | Algorithmic identity | Cheney-Lippold (2011) |
| Numerical identity dimensions | Datafication | Kitchin (2014) |
| Alternative algorithm modes | Platform logic | van Dijck (2013) |
| Local data processing | Datafication and privacy | van Dijck (2014) |
| Algorithm transparency | Algorithmic imaginary | Bucher (2017) |
| Adjustable scoring priorities | Algorithmic power | Noble (2018) |

The programming functions are therefore intended to support the critical research question rather than simply provide technical interactivity.

Each computational feature contributes to the investigation of how digital identity is constructed, interpreted or challenged.

---

## 11. Project Development and Iteration

The project builds on earlier creative coding work exploring digital identity through interactive questionnaires and generative portraits.

The expanded design moves beyond a single fixed algorithmic representation by introducing alternative scoring systems.

### 11.1 Initial Design

The earlier design focused on:

- An interactive questionnaire.
- A rule-based identity profile.
- Generative digital portraits.
- Manual parameter adjustments.
- Image export.

### 11.2 Expanded Design

The expanded version introduces:

- Three algorithm modes with different priorities.
- Weighted scoring calculations.
- Comparative numerical visualisations.
- Explicit algorithm weight explanations.
- Detailed calculation transparency.
- A distinction between algorithmic recalculation and manual output adjustment.
- Expanded critical and academic explanations.

### 11.3 Development Rationale

Manual parameter adjustments demonstrate that a visual representation can be changed.

However, they do not independently demonstrate how changing the rules of classification influences an identity profile.

The alternative algorithm modes address this conceptual distinction by recalculating the original questionnaire responses using different weights.

This development strengthens the relationship between the project's programming functions and its critical research question.

The project consequently moves from visualising a single computed identity towards examining the computational construction of multiple possible identities.

---

## 12. Technical Challenges and Design Considerations

### 12.1 State Management

The application distinguishes between the original questionnaire responses, baseline identity scores and experimental output.

This separation is necessary to preserve the original profile while allowing users to experiment with alternative representations.

### 12.2 Dynamic Updates

Changes in the selected algorithm need to be reflected consistently across the experimental portrait, score bars, numerical values, sliders and calculation explanations.

The application uses a shared update function to coordinate these interface changes.

### 12.3 Score Boundaries

Scores are constrained to the range 0–100 to maintain consistent visual parameters.

However, this introduces a limitation because different raw scores can produce identical final values when they exceed the permitted boundaries.

The comparison interface identifies affected dimensions to make this limitation visible.

### 12.4 Animation Management

Animated portraits require repeated Canvas rendering.

Animation lifecycle management is necessary to avoid previous portrait instances continuing unnecessarily when the questionnaire is restarted.

### 12.5 Separation of Responsibilities

The questionnaire, scoring rules and interface logic are located in index.html, while the generative portrait system is maintained separately in portrait.js.

This structure separates identity calculation from visual rendering.

It also supports future development because changes to scoring rules can be distinguished from changes to the portrait engine.

### 12.6 Accessibility

The visual nature of generative portraits creates accessibility challenges.

Numerical scores, textual explanations and calculation summaries provide alternative ways of understanding the experiment.

These considerations describe the technical requirements and design choices of the project.

Further testing is necessary to evaluate their effectiveness across different devices and user needs.

---

## 13. Privacy and Ethical Considerations

The application is designed to process questionnaire responses and identity scores locally in the user's browser.

The project does not implement:

- User registration.
- A personal information database.
- Server-side collection of questionnaire responses.
- Behavioural tracking through the application logic.
- Machine-learning-based profiling.

Questionnaire responses are held in temporary browser memory.

Generated portraits can be downloaded directly to the user's device.

The application does not request names, addresses or other direct personal identifiers.

However, ordinary website hosting and external reference links may involve standard network requests.

Van Dijck (2014) highlights critical concerns about the treatment of personal information as data.

The use of local processing represents an attempt to minimise unnecessary data collection within the scope of this project.

The project must not be used for psychological assessment, behavioural prediction or consequential decisions about individuals.

Its scoring categories and visual representations are designed for critical and artistic exploration rather than empirical measurement.

---

## 14. Accessibility and Responsive Design

The interface includes:

- Responsive layouts for different screen widths.
- Native buttons and range inputs.
- Visible keyboard focus indicators.
- Accessible slider labels.
- Numerical alternatives to visual portrait information.
- Expandable explanation sections.
- Status updates for algorithm selections.
- Textual descriptions of the scoring process.
- Reduced-motion styling for interface transitions.

These design features aim to support accessibility.

They do not establish full compliance with accessibility standards.

Further keyboard, screen-reader, reduced-motion, mobile and cross-browser testing is necessary.

---

## 15. Testing and Evaluation

Testing was conducted to evaluate the technical functionality and conceptual effectiveness of the project following its deployment on GitHub Pages.

Browser-based functional testing focused on the questionnaire, generative portraits, algorithm selection, score comparison and interactive controls.

| Test | Expected Result | Status |
| --- | --- | --- |
| Start questionnaire | First question appears | Passed |
| Complete five questions | Results page appears | Passed |
| Previous question | User can revise an earlier answer | To verify |
| Original portrait | Baseline portrait displays correctly | Passed |
| Experimental portrait | Second portrait displays correctly | Passed |
| Balanced Algorithm | Original scoring weights are applied | Passed |
| Engagement-focused Algorithm | Engagement-related weights are applied | Passed |
| Privacy-focused Algorithm | Privacy-related weights are applied | Passed |
| Score comparison | Experimental values update correctly | Passed |
| Original profile | Original scores remain unchanged | Passed |
| Manual sliders | Experimental portrait responds to adjustments | Passed |
| Reset Manual Adjustments | Selected algorithm scores are restored | Passed |
| Reset Algorithm | Balanced Algorithm is restored | Passed |
| Calculation transparency | Displayed calculations match the scoring logic | To verify |
| PNG download | Portrait can be saved and opened | Passed |
| Start Again | Questionnaire restarts without previous responses | Passed |
| Mobile layout | Interface adapts to narrow screens | To verify |
| Keyboard navigation | Main controls can be operated using a keyboard | To verify |
| Reduced motion | Motion preferences are respected | To verify |

The functional testing results indicate that the core questionnaire, algorithmic scoring, generative portraits and interactive controls operate as intended.

Further testing is required to evaluate calculation transparency, mobile responsiveness, keyboard accessibility, reduced-motion preferences and extreme answer combinations.

Although functional testing demonstrates the technical operation of the project, it does not establish whether users fully understand its critical argument concerning digital identity and algorithmic classification.

Structured user evaluation remains an important opportunity for future development.
### 15.1 Evaluation Questions

Potential user evaluation could investigate:

- Whether users understand the difference between the three algorithm modes.
- Whether users recognise that the scores are subjective.
- Whether the visual comparison communicates algorithmic influence effectively.
- Whether the transparency section makes the calculations understandable.
- Whether users distinguish algorithm selection from manual output adjustment.
- Whether the experience encourages critical reflection on digital identity.
- Whether users feel that the generated portraits adequately represent their preferred online identities.

No formal user evaluation results are claimed in this documentation.

---

## 16. Limitations

The project has several important limitations.

### 16.1 Limited Questionnaire

Five questions cannot capture the complexity of human behaviour or digital identity.

### 16.2 Subjective Categories

Visibility, Expression, Privacy and Interaction are selected design categories rather than universal dimensions of identity.

### 16.3 Non-Validated Scoring

The answer effects and algorithm weights are illustrative and have not been empirically validated.

### 16.4 Simplified Algorithmic Models

Commercial digital platforms use substantially more complex data collection, classification and recommendation systems.

The project's three modes provide simplified hypothetical examples.

### 16.5 Score Clipping

Restricting scores to 0–100 can conceal differences between underlying raw calculations.

### 16.6 Visual Interpretation

Particle brightness, density, movement and masking may be interpreted differently by different users.

### 16.7 Algorithmic Transparency

Although the project exposes its scoring rules, transparency does not necessarily ensure that all users understand the underlying computational processes.

### 16.8 Accessibility

The Canvas portraits remain primarily visual experiences, despite the inclusion of numerical and textual alternatives.

### 16.9 Evaluation

Without systematic user research, the project cannot establish whether all users interpret its intended critical message in the same way.

### 16.10 Representation and Inequality

Although Noble's (2018) research provides an important critical perspective on algorithmic inequality, the project does not model specific forms of racial, gendered or institutional discrimination.

Its contribution is limited to demonstrating how selected design assumptions influence computational representations.

---

## 17. Future Development

Potential future improvements include:

- Conducting structured usability testing.
- Investigating how different users interpret the portraits.
- Developing alternative visualisation methods.
- Improving accessibility and keyboard interaction.
- Allowing users to define their own algorithm weights.
- Introducing more flexible identity categories.
- Comparing raw and constrained scores more extensively.
- Exploring research-informed scoring approaches.
- Developing more detailed explanations of algorithmic uncertainty.
- Investigating the relationship between algorithmic classification and platform governance.
- Exploring how the project could address broader questions of algorithmic inequality.

These developments could support a more detailed exploration of digital identity and computational representation.

---

## 18. How to Use

1. Open the live website.

2. Select "Start Your Digital Identity Experiment".

3. Answer the five questionnaire questions.

4. Review the four identity scores.

5. Compare the Original Portrait and Experimental Portrait.

6. Select one of the three algorithm modes.

7. Observe changes in the experimental scores and portrait.

8. Examine the algorithm weights and numerical comparisons.

9. Use the sliders to manually adjust the experimental profile.

10. Explore the scoring rules and calculation explanations.

11. Read the critical reflection and academic context.

12. Download either portrait as a PNG image if desired.

13. Use the reset controls or select "Start Again" to repeat the experience.

---

## 19. References

Bucher, T. 2017. The algorithmic imaginary: exploring the ordinary affects of Facebook algorithms. *Information, Communication & Society*. 20(1), pp.30–44. Available from: https://doi.org/10.1080/1369118X.2016.1154086

Cheney-Lippold, J. 2011. A new algorithmic identity: soft biopolitics and the modulation of control. *Theory, Culture & Society*. 28(6), pp.164–181. Available from: https://doi.org/10.1177/0263276411424420

Goffman, E. 1959. *The Presentation of Self in Everyday Life*. New York: Doubleday.

Kitchin, R. 2014. *The Data Revolution: Big Data, Open Data, Data Infrastructures and Their Consequences*. London: SAGE.

Noble, S.U. 2018. *Algorithms of Oppression: How Search Engines Reinforce Racism*. New York: New York University Press. Available from: https://nyupress.org/9781479837243/algorithms-of-oppression/

van Dijck, J. 2013. *The Culture of Connectivity: A Critical History of Social Media*. New York: Oxford University Press. Available from: https://doi.org/10.1093/acprof:oso/9780199970773.001.0001

van Dijck, J. 2014. Datafication, dataism and dataveillance: Big Data between scientific paradigm and ideology. *Surveillance & Society*. 12(2), pp.197–208. Available from: https://doi.org/10.24908/ss.v12i2.4776

---

## 20. Technical Resources

MDN Web Docs. Canvas API.

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API

MDN Web Docs. Window: requestAnimationFrame() method.

https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame

MDN Web Docs. HTMLCanvasElement: toDataURL() method.

https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toDataURL

MDN Web Docs. Document Object Model (DOM).

https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model

GitHub Docs. GitHub Pages.

https://docs.github.com/en/pages

These technical resources are provided as relevant programming documentation, separately from the academic literature.

---

## 21. Final Reflection

Who Am I Online? combines programming, creative visualisation and critical digital media theory to explore the relationship between data and identity.

The project demonstrates that computational representations are shaped by decisions about what to measure, how to categorise information and how to interpret behavioural data.

These questions connect to wider academic discussions of self-presentation, datafication, algorithmic identity, platform logic and computational power (Goffman, 1959; Cheney-Lippold, 2011; van Dijck, 2013; Kitchin, 2014; van Dijck, 2014; Bucher, 2017; Noble, 2018).

Through alternative scoring modes, comparative portraits and transparent calculations, the experience makes these decisions visible and open to questioning.

The distinction between algorithmic recalculation and manual adjustment highlights the relationship between computational classification and individual agency.

The project does not attempt to discover a user's true digital identity.

Instead, it invites users to consider the limitations of algorithmic classification, the subjectivity of computational representation and the importance of individual agency.

Its central argument is that human identity cannot be fully reduced to numerical data or computational representation.

**You are more than your data.**

---

### Module Information

COMM2754

Assessment 2: Critical Programming Project

### Project Links

Live Website:

https://yunge424.github.io/who-am-i-online/

Source Code:

https://github.com/yunge424/who-am-i-online

---
