### Phase I: Feasibility
	In software, the results of a feasability study are always 'yes'.
		-Bruce Webster

#### 1. Problem Statement
The problem statement will inform subsequent functionalities and pivots.

#### 2. List Functionalities
Functionalities will inform PoCs and taskflows. There are two types:
- Experimental
- Familiar

#### 3. PoCs
Complete one or more PoC for every experimental functionality. This helps 1) prove the viability of the larger product and 2) helps to pivot early.

I have found myself wanting to skip this step until I put out a taskflow. I guess it just depends how soon I want to know if the product will work out.

### Phase II: Planning
#### 4. Choose a Name
Choose a name to:
- Create Github, Figma, and Flutter projects
- Describe the product to others

#### 5. Create a repo and documentation
1. Create a repo
2. `flutter create [app_name]`
3. Upload to repo
4. Clone Github wiki to app_name/docs/
5. Add docs/ to app_name/.gitignore
6. Open in Obsidian
7. Setup Obsidian Git plugin
8. Put your problem statement and functionalities in documentation

```
NOTE on creating tickets:
At this point in the ProductFlow, the product is too amorphic to be encapsulated and divided into bite-sized tickets. Any tickets made would be too vague and broad to be useful.
```
#### 6. Paper Prototype
Although I'm allergic to paper, creating some initial concept drawings and running them by the end-user can turn a fever-dream product into something buildable.

#### 7. Taskflows
Create a Figma! Use my custom Taskflows design to diagram the steps required to complete each functionality. These taskflows will:
- Inform subsequent designs
- Inform user tests

#### 8. Create a Theme

To choose a color palette, I've used [material design pallete](https://www.materialpalette.com/blue/amber), although [this tool](https://m2.material.io/design/color/the-color-system.html#tools-for-picking-colors) is recommended.

Colors:
- Primary: What I like
- Secondary: An alternative to primary
- Tertiary: An accent color to spice things up

I then used the Material Theme Builder in Figma to generate a theme.

#### 9. Create a Logo
1. Use [Looka](https://looka.com/dashboard) to get started on a logo!
2. Convert the logo to svg
3. Build a logo suite along these dimensions:
	- At least two sizes, full and icon. More if necessary.
	- Colored and non-colored
	- Light and dark
	In total, that should produce at least 8 logos. Adding a third size would make 12.

#### 10. Build a Prototype

Add Components and Prototype pages to your Figma!

Follow the previous taskflows to assemble a prototype. Use components from a design kit; keep in mind that Flutter uses Material 3 by default. Use the theme to customize those components for the app.

Use Material design icons since those are most readily available in Flutter.

#### 11. Test the Prototype

   Create a testing script. For tasks, look at the leaf nodes of the taskflows. Measure these criteria:
   - Product effectiveness
	The degree to which the product addresses the user's problems. Is it actually what they're looking for?

   - Ease of navigation
	How easy it is for the user to navigate the interface. Can they find what they need?

   - Product feel
	How the product makes the user feel. Is it clunky, busy, confusing, or obnoxious?

#### 12. Data Design
Use draw.io to create UMLs that show how the data is stored in the DB, how it is accessed, and how dependency inversion is preserved.

### Phase III: Build
#### 12. Build the Tests
Build tests for each frontend widget and backend microservice. Building tests first will reveal how well the app has been thought out.

#### 13. Build the App
Turn the UI and data designs into a reality one feature at a time. Build to the tests, causing them to pass one at a time. 

#### 14.  Test the App
Test the first working prototype with end-users. Iterate according to findings. Each bugfix should result in a ticket, a fix, and a test.

#### 15. Deploy the App
It's at this point that the app might need hosting, BaaS, a business model, etc. Good luck!