# Where do designers go when anyone can build?

About a month ago, I travelled to Stockholm to spend time with our design community. It had been a while since we’d seen each other in person, and it was lovely to catch up with old friends and managers I’d worked with.

During the visit, we invited two speakers—one from OpenAI and one from Lovable—to share how they use AI in their daily work. Among the examples they showed were designers opening pull requests. Until recently, I would have associated that almost exclusively with developers. Now I do it myself.

In an earlier reflection, I wrote about [where AI genuinely helps designers](What%20AI%20is%20change%20for%20designers.md). In Stockholm, I hosted a workshop around a question many of us have probably asked ourselves by now: *What can we do as designers that AI can’t?*

Two directions kept coming up. One was to move closer to engineering and take more responsibility for delivering the product. The other was to take on more of what a product manager does—understanding the business, making trade-offs, and deciding what deserves to be built in the first place.

Over the past month, I’ve been testing both directions across two very different projects: one close to delivery, and another still at a high-level concept stage. Together, they’ve reshaped how I think about where design creates value.

## Closer to delivery

For my delivery project, I wanted to see if I could get through the whole thing without opening Figma. I was also curious how much of the code I produced could actually be reused by developers.

### Why I still went back to Figma

For most common interactions, vibe coding worked surprisingly well. I built the first two versions very quickly. I could show how the product would behave, give people something real to click through, and make changes while the conversation was still fresh. I used to spend a long time wiring up flying noodles in Figma just to get to that same discussion.

Then I hit a more complicated problem: a file management system with a structured five-layer folder hierarchy. AI proposed a solution built from familiar components and standard interaction patterns. Every individual piece looked right and behaved as expected—but combined, the whole experience felt convoluted and unconvincing. It actually made the underlying logic harder to follow.

In the end, I deleted it and opened Figma. When interactions get complex, I still need a spatial canvas where I can sketch a few approaches side by side, trace the end-to-end journey, and weigh the trade-offs before committing to another build. Prompting is great for moving forward in a straight line; Figma is still better for thinking in two dimensions.

### A little development knowledge goes a long way

This project also made me appreciate how much basic technical literacy helps. Users needed to create three types of content—news, banners, and alerts—across different scenarios, with certain controls appearing or disappearing depending on the context.

In Figma, I might have laid out all three screens side by side and left the implementation structure to engineering. An experienced developer looking at those frames would immediately recognise that a single, configurable page could handle all three cases—in fact, I’d be surprised if they built three separate ones.

AI didn’t make that leap on its own; it generated three separate pages. Because I know some HTML and JavaScript, I spotted the duplication straight away and asked it to merge them into one. That single decision simplified the structure and reduced future maintenance effort before a developer ever touched the code.

### New deliverables, and new empathy for engineers

Trying to produce reusable code also changed how I think about design deliverables. Instead of only polishing screens, I found myself organising reusable components and thinking about how to document patterns clearly—not just for teammates, but for AI tools reading the codebase.

It also gave me a much deeper appreciation for engineers. Building with AI is cheaper than it used to be, but it doesn’t magically eliminate effort. Waiting for code to generate, debugging edge cases, and fixing unintended side effects made me understand far better why a "small" change requested by a designer often takes real time to build properly.

As for whether developers can actually reuse what I’ve built—that part of the experiment is still in progress. It looks promising, and I’m waiting to see how much of it survives into production.

## Closer to what to build

One of the ideas I took away from Stockholm was how short the distance between having an idea and learning from it can be: build something, put it in front of people, and learn from their reactions. I’ve genuinely enjoyed working that way.

### Defining what to build matters more than building

At the same time, I’ve been working on a separate project at a very early concept stage: a task-based application designed to help our end-users focus on their most important work.

Here too, I built the first two prototypes very quickly—partly because I didn’t yet understand the full complexity of the business.

The deeper I went, the trickier the core problem became. Depending on where users are in their workflow, they think about a "task" from completely different perspectives—sometimes anchored to an order, sometimes an article, sometimes a product, and sometimes a market. To make a task-based application actually work, we need a unified way to model and surface those tasks. That kind of conceptual complexity is very difficult for AI to untangle from a prompt or a Markdown spec.

So I stopped building for a while.

Instead, I went back to the fundamentals: running workshops, interviewing users, and working through requirements with stakeholders. I needed to see the bigger picture, map the core user scenarios, and clarify what information people actually needed at each step.

Interestingly, the more time I spent understanding the business, the less confident I became in those first two versions I’d built so quickly. Building is cheaper than ever—but building fast doesn’t mean you’re building the right thing. Defining the problem is still where most of the real work happens.

### When everyone can build

Around the same time, a colleague shared an AI-generated prototype they had built. At first glance, the output looked finished and completely reasonable.

Look a little closer, though—especially in the context of our actual product—and the gaps showed up quickly. It didn’t align with our design system, and its information architecture clashed with how the rest of the product works. That’s completely understandable: my colleague isn’t a designer, and they shouldn’t be expected to carry all of that craft and system context.

For me, that moment captured the other side of this shift. Everyone can build now, which is exciting because ideas can move faster than ever. Yet it also makes each role’s core competence *more* important, not less. Craft, systems thinking, and product context are what separate something that merely "looks finished" from a decision that actually works in the real product.

It also changes what design teams need to do next: evolving our design systems so AI can use them effectively, and finding better ways to partner with—and guide—colleagues who can now prototype independently.

## Where this leaves us

Working across both projects has made one thing clear to me. Moving closer to delivery—opening pull requests, spotting cleaner abstractions, and speaking more fluently with developers—is genuinely valuable. So is moving closer to product definition, where the real bottleneck isn’t how fast we can generate screens, but whether we’re solving the right problem at all.

I’m still in the middle of both projects, so I don’t have a neat final verdict on how much of my code will ship unchanged, or what the final task model will look like. What feels much clearer to me now is where the design role itself is heading.

Some designers will move closer to engineering. Others will take on more product responsibilities. Many will do both.

What concerns me most is the designer sitting passively in the middle—still waiting for someone else to clarify the requirements and tell them what to design.

