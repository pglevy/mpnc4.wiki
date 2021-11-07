This is where I'll shape a few of the ideas into something more concrete I can build a project around.

This approach is inspired by [Shape Up](https://basecamp.com/shapeup), along with a mash-up of the [Lean](https://leanstack.com/lean-canvas) and [Lean UX](https://jeffgothelf.com/blog/leanuxcanvas-v2/) canvases.

## Big Picture Portfolio

### Creator Canvas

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