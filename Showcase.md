## Assignment 2: Automation and Database

### Automation

I did a few projects for this assignment. Since there may be limitations because of the accounts I'm using, I've recorded short videos to demonstrate each one. Because I'm using a free Loom account, each video is under 5 minutes.

#### Mannerly-mail

* Goal: Create a guided composition experience to encourage better email etiquette.
* Why: Many people still write bad emails that include too many recipients, too much content, and no clear call to action.
* Approach: Use a Google Form to provide people with specific prompts; then compile their answers into an email and send it to them for review. Automation by Zapier.
* Notes:
  * First I created a [zap that drafts an email in Gmail](https://zapier.com/shared/514e263ecf5dd8b7198baf3508ce183c260773ba), but I wanted it to feel like an end-customer service (not a customizable zap), so I created [another version that sends the draft to the creators](https://zapier.com/shared/97e9c30cb140da9893e34ff48ab3a165a4850047) so they can review the content and send the email themselves.
  * I pulled the Google Form into a [one-page website on GitHub](https://pglevy.github.io/mannerly-email/) to make the experience more realistic.

[**Watch the Mannerly-mail demo on Loom**](https://www.loom.com/share/edd7c24d8fdf4e43a847c111ab978d90)

#### Create GitHub Issues without an account

* Goal: Enable people to provide feedback on GitHub projects without having to create a GitHub account.
* Why: Creating a way for people to report bugs or make suggestions directly into your repo without them having interact directly with GitHub lowers the barrier to getting feedback on your project.
* Approach: Use a Google Form to create an [issue template](https://forms.gle/TVhXNm3WJ2cwQiwZ6); then use the responses to populate a GitHub Issue directly in a repository. [Check out the zap](https://zapier.com/shared/4282473c971cd264d37484be90022dbe7e645691).

[**Watch the GitHub Issue Creator demo on Loom**](https://www.loom.com/share/dba7b1e01abd4b3cb1c10fce8067f071)

#### Yo World

* Goal: Create a basic clone of the [HEY World](https://www.hey.com/world/) service that enables you to publish your writing in a blog-style format just by sending an email from your HEY email address. (HEY is a paid email service from the makers of Basecamp.)
* Why: Because I love the simplicity of this approach, and I just wanted to try to recreate it.
* Approach: Use Gmail to send content to Notion as a new "post" in a "blog;" then tweet out a message about the new post. Automation by Integromat.
* Notes:
  * Because Twitter is a premium connection, the automation doesn't work live but the tests are successful.
  * This approach only works with text content.
  * Notion works pretty well by itself as a simple blogging tool since you can publish a parent page and add posts under that one.

[**Watch the Yo World demo on Loom**]()

### Database

#### Inspirational Tweets

* Goal: Easily capture content on Twitter for future processing and send out periodic reminders by picking some at random.
* Why: There's great content on Twitter but it's not easy to go back and find or do anything with tweets you've liked or bookmarked.
* Approach: Use one [zap to create records in Airtable for liked tweets](https://zapier.com/shared/d6ffa07816b9c467e1fdf19a1231c11bc1d6468c); then use a second tweet to periodically pick a tweet at random and send out a new tweet as a reminder about the one from the base.
* Notes:
  * Because the second zap is multi-step, it can't be turned on or shared with a free account.
  * Initially I was manually entering the range for picking a random number to grab a tweet from the database. I automated this by setting up a "count" field in the database and using a step in the zap to grab that number to use in setting the range to pick the random number from. (Hat tip to [@joshkimber](https://twitter.com/joshkimber) for a comment that helped me figure this out.)

[**Watch the Inspirational Tweets demo on Loom**](https://www.loom.com/share/465a2da144d04217bd19a89f98e0dcbe)

## Assignment 1: Landing page

* Goal: Create a landing page to capture emails as a way of engaging interest in value prop for portfolio tracker app.
* Followed guidance from [Julian Shapiro on creating landing pages](https://www.julian.com/guide/growth/landing-pages).
* Went through [value prop exercise](https://github.com/pglevy/mpnc4/projects/2).
* Built page in Webflow using [Metric template](https://webflow.com/templates/html/metric-business-website-template).
* Created zap to send email submissions to Google Sheet.
* [Published to Webflow](https://big-picture-portfolio.webflow.io/).

### Power-up
* Goal: Create a membership-based organization in GitHub to start building community around _GitHub for No-Coders_.
* Created org in GitHub.
* Created membership product in Gumroad.
* Tried using [one-click Heroku app](https://github.com/thundergolfer/automated-github-organization-invites) to auto-generate org invites after people sign up for membership and enter their GitHub username, but this didn't work (internal server error).
* Used Google Form instead, which requires sending invites manually.
* [Published product page in Gumroad](https://philiplevy.gumroad.com/l/githubfornocoders).

