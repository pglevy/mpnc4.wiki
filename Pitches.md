This is where I'll shape a few of the ideas into something more concrete I can build a project around.

This approach is inspired by [Shape Up](https://basecamp.com/shapeup), along with a mash-up of the [Lean](https://leanstack.com/lean-canvas) and [Lean UX](https://jeffgothelf.com/blog/leanuxcanvas-v2/) canvases.

## Teen peer tutoring service

### Problem

Because of pandemic, kids at local elementary school have fallen behind in math and need tutoring help. Principal has reached out to my daughter, a sophomore who has been tutoring for a couple years now, about organizing some volunteers to help out.

### Appetite

Whatever I can get done by ~~12/3~~ _by the end of course_.

### Solution

A two-sided "market" to match tutors with students with some help from a student coordinator. The main purpose of the app is to help the student coordinator make useful decisions on how to set up matches, for example, grouping students with similar need or pairing students with tutors who they've met with before and established some rapport.

The situation is still evolving, but we're imaging something like this:

- [Teachers identifies student and need](https://codepen.io/pglevy/pen/QWqwNZr).
- Tutor coordinator recruits volunteer tutors.
- [Tutors sign up and enter availability](https://codepen.io/pglevy/pen/WNZbwWJ).
- [Student coordinator matches students with tutors](https://codepen.io/pglevy/pen/ZEXGzBr).
- Tutor captures notes from sessions.
- Student coordinator validates session.

### Rabbit holes

- Not sure how we're going to validate sessions, but this would be helpful for students to be able to verify volunteer hours.

### No-gos

- Capturing minors' (under 13) personal data.


## Big Picture Portfolio

### Creator canvas

Here's a high-level view of the business idea. Below are more details on the problem, solution, and approach.

![bp-portfolio canvas](https://user-images.githubusercontent.com/5177337/140655231-04cdd0bd-5451-457b-87e0-14229dc251f3.jpg)

### Problem

_The raw idea, a use case, or something we’ve seen that motivates us to work on this_

When it comes to investing for retirement, it's not too hard to end up with a collection of accounts: You roll some 401ks from old jobs into an Individual Retirement Account. You have a 401k at your current job. Maybe you have a taxable account with some old stocks in it. Then you get married and now you have your spouse's money in the mix. These accounts may be at different institutions. They probably have different options available. You might actively contributing to some but not others. How do you get a handle on the overall balance of aggressiveness and risk profile across all of these vehicles?

There are some account aggregator and syncing options available, but sometimes they don't really let you pull everything together, or they're constantly trying to push other financial products on you like credit cards and advisors. Many DIY investors resort to the tried and true spreadsheet for manually entering current values and summarizing the data in a way that makes sense to them (not how aggregators necessarily group things.)

Some important questions that DIY investors ask themselves are:
- What is my overall balance between offense (pursuing returns) and defense (mitigating risks)?
- How do my actual bucket allocations compare to my targets?
- How many dollars do I need to move around to get things back toward the balance I'm comfortable with?

These surprisingly simple questions are surprisingly hard to answer with the free, aggregator tools I have seen.

### Appetite

_How much time we want to spend and how that constrains the solution_

I will focus on producing a solution during the Makerpad No-Code Fundamentals course, which ends on 12/16/2021.

### Solution

Like other DIY investors, I have created a Google Sheet with some basic organization, aggregation, and formulas to give me a big picture view of my overall investment stance. My solution is to adapt this into a better user experience by converting the spreadsheet to an app. Since Glide is all about building an app based on a Google Sheet, it seems particularly suited to this application.

These are some of the basic tasks people would need do:
- Define target offensive/defense balance
- Define buckets, allocations, and whether they are offense or defense
- Add holdings and market values
- Update holdings and market values periodically
- See discrepancy between targets and actual in dollars

Here are some screenshots from the spreadsheet that show some representations of the data and what-if scenarios:

![current stance](https://user-images.githubusercontent.com/5177337/140654980-5993b6be-68e5-4160-9d73-0d580dd59373.jpg)

![what-if-allocations](https://user-images.githubusercontent.com/5177337/140654985-6e8482f7-80ec-4d15-8e12-3370ad9bb8cc.jpg)

![allocations](https://user-images.githubusercontent.com/5177337/140654984-3442fcd6-348b-4564-9a5d-487aa42d79bd.jpg)

### Rabbit holes

_Details about the solution worth calling out to avoid problems_

I started playing around with Glide and importing some data to see if what I want to do seems feasible. It looks like it, but I don't know enough about the tool and how I will implement the solution to know what specific challenges I might run into.

Overall the approach is pretty straightforward: enter some numbers, total them, calculate percentages, display them in an aesthetically pleasing way.

As a potentially "premium" feature set, I may explore things like tracking changes, journaling, and periodic (long-term) prompts to check on things once in a while to make sure things haven't drifted too far away from your targets. But these are nice-to-haves and don't need to be part of the first version.

### No-gos

_Anything specifically excluded from the concept: functionality or use cases we intentionally aren’t covering to fit the appetite or make the problem tractable_

Part of the benefit of this app idea is that it's actually better for most investors to "set it and forget it." Figure out a stance you're comfortable with and don't fiddle with things unless something changes dramatically that affects your situation. That means we're not focused on anything relating to syncing or short-term updates/notifications.

## Mindful Email Composer

### Creator canvas

![Mindful_email_composer_canvas](https://user-images.githubusercontent.com/5177337/140656366-e5e16588-c6e0-452b-9db6-4cbf1e3421f9.jpg)

### Problem

Emails are hard to do well, and current clients do almost nothing to help. Sometimes there's not enough information to know what to do with them, but more frequently, they're long-winded without a clear call-to-action. So people waste time trying to figure out if they're important. Or they get overloaded and just ignore them altogether.

The Basecamp team made great strides recently with the release of the [HEY! email service](https://www.hey.com/). They included some really innovative features that make you rethink email, but when it comes to composing the actual content, it's pretty similar to existing clients: a blank slate with no guidance on what makes a good email.

### Appetite

I will focus on producing a solution during the Makerpad No-Code Fundamentals course, which ends on 12/16/2021.

### Solution

To address this issue, people need a more guided experience to composing emails. They should be prompted to think about things like who needs to be included on it, what action do you want them to take, and what information they need to take that action. This guided experience can take the form of a "wizard" where each prompt is provided separately, along with guidance on what to include for that prompt. With all the content needed, the app will then format the actual email and open it for sending in the composer's client of choice.

### Rabbit holes

This app is essentially a form that captures content and re-packages it. Focus on what is needed to result in a clear, concise email.

### No-gos

The intention at this time is not to actually send emails from this app or integrate directly with email clients.