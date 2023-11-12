## Steps
#### 1. Start the documentation
1. Create a new Github repository
2. Clone the wiki

#### 2. **Problem Statement**
   The problem statement will inform subsequent functionalities and pivots.

3. **List Functionalities**
   Functionalities will inform PoCs and userflows. There are two types:
   - Experimental
   - Familiar

4. **PoCs**

   Complete one or more PoC for every experimental functionality. This helps 1) prove the viability of the larger product and 2) helps to pivot early.

<br>

4. **Choose a Name**

   Choose a name to:
   - Create Draw.io, Figma, and Flutter projects
   - Describe the product to others

<br>

5. **Create tickets**

   Look ahead and create tickets for what needs to be done. Pace yourself and replan often.

<br>

6. **Taskflows**

   Use draw.io to diagram the steps required to complete each functionality. These taskflows will:
   - Inform subsequent designs
   - Inform user tests

<br>

7. **Paper Prototype**

   For experimental functionalities, build and test a paper prototype to inform the resulting designs.

<br>

8. **Create a Theme**

   To choose a color pallete, I used [material design pallete](https://www.materialpalette.com/blue/amber), although [this tool](https://m2.material.io/design/color/the-color-system.html#tools-for-picking-colors) is recommended.

   Colors:
   - Primary: What I like
   - Secondary: An alternative to primary
   - Tertiary: An accent color to spice things up

   I then used the Material Theme Builder in Figma to generate a theme.

<br>

9. **Build a Prototype**

   Create a Figma with at least two pages: 1) Components and 2) Prototype.

   Follow the previous taskflows to assemble a prototype. Use components from a design kit; I used Material 3. Use the theme to customize those compoenents for the app.

   Use Material design icons since those are most readily available in Flutter.

<br>

10. **Test the Prototype**

   Create a testing script. Each taskflow should turn into a task. Measure these criteria:
   - **Product effectiveness**
     
     The degree to which the product addresses the user's problems. Is it actuallly what they're looking for?

   - **Ease of navigation**

     How easy it is for the user to navigate the interface. Can they find what they need?

   - **Product feel**

     How the product makes the user feel. Is it clunky, busy, confusing, or obnoxious?

<br>

11. **Data Design**

    Use draw.io to create UMLs that show how the data is stored in the DB, how it is accessed, and how dependency inversion is preserved.

<br>

12. **Build the Tests**

    Build tests for each frontend widget and backend microservice. Building tests first will reveal how well the app has been thought out.

<br>

13. **Build the App**

    Turn the UI and data designs into a reality one feature at a time. Build to the tests, causing them to pass one at a time. 

<br>

14.  **Test the App**

     Test the first working prototype with end-users. Iterate according to findings. Each bugfix should result in a ticket, a fix, and a test.

<br>

15. **Deploy the App**
    It's at this point that the app might need hosting, BaaS, a business model, etc. Good luck!