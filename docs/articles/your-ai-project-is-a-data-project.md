---
title: "Your AI Project Is a Data Project in Disguise"
description: "Most AI pilots impress in the demo and disappoint on the day job. Matthew Gibbons on the two unglamorous questions that decide them: what does the system actually see, and how would we know it's working here?"
author: "Matthew Gibbons"
date: "2026-12-18"
updated: "2026-12-18"
date_display: "18 December 2026"
read_time: "6 min read"
tags:
  - AI
  - Adoption
  - Careers
type: article
render_macros: true
hero_pill: "Two unglamorous questions"
hero_quote: "The model is the part you buy. The data and the evaluation are the parts you already own."
summary:
  - "The difference between an impressive AI demo and a disappointing deployment is almost never the model. It's the data the system meets on Monday morning, and whether anyone designed a fair test for it."
  - "Two unglamorous questions decide most AI projects before they start: what does the system actually see? And how would we know it's working here?"
  - "Models are rapidly becoming a commodity. Your organisation's data, and the people who can interrogate it, are not."
takeaways:
  - label: "Ask before you sign"
    text: "What the system will see in your workflow, and whether anyone has checked it resembles what it was demonstrated on."
  - label: "Set the test up first"
    text: "Agree the number, the before-and-after comparison, and cases the tool hasn't already seen, before falling for it."
  - label: "Keep the skills in-house"
    text: "Most organisations will buy their AI. Nobody can buy the people who understand the organisation's own data."
discussion:
  - "Take an AI tool your organisation uses or is considering. Can anyone in the room describe, specifically, what data it sees in your workflow, and how that differs from the data it was demonstrated on?"
  - "What would a fair \"before and after\" test look like for that tool? What number would have to move, and is anyone measuring it the same way on both sides?"
  - "Who in your team is closest to your organisation's data as it really is? What would it take for that knowledge to reach the people making the AI decisions?"
related:
  - tag: "Adoption"
    title: "Designing for Co-Ownership in the Age of Augmented Learning"
    description: "Mo Warsame on the difference between reviewing AI output and exercising real judgement."
    href: "../designing-for-co-ownership/"
  - tag: "Careers"
    title: "AI Won't Replace the Apprentice Software Engineer. But It Will Redefine Them."
    description: "Scott Kenyon on why the real skill is knowing whether AI's answer is the right one."
    href: "../ai-wont-replace-the-apprentice-software-engineer/"
  - tag: "AI"
    title: "Don't Make AI Your Single Point of Failure"
    description: "Matt Lucas on sub-sea cables, outages, and why resilient systems need alternative routes."
    href: "../dont-make-ai-your-single-point-of-failure/"
---

# Your AI Project Is a Data Project in Disguise

{{ article_hero(page) }}

{{ article_summary(page) }}

{{ article_takeaways(page) }}

There is a good chance your organisation ran an AI pilot this year. There is a good chance it was impressive. And there is a reasonable chance that, somewhere between the demo and the rollout, the shine came off.

<figure class="de-demo-dayjob">
  <div class="de-demo-dayjob__card is-demo">
    <p class="de-demo-dayjob__where">In the meeting</p>
    <p class="de-demo-dayjob__answer"><span aria-hidden="true">✓</span>Answered everything crisply</p>
  </div>
  <p class="de-demo-dayjob__gap" aria-hidden="true"><span>Demo</span><i></i><span>Rollout</span></p>
  <div class="de-demo-dayjob__card is-dayjob">
    <p class="de-demo-dayjob__where">Once it met the day job</p>
    <ul>
      <li>Hedging</li>
      <li>Missing</li>
      <li>Inventing</li>
    </ul>
  </div>
</figure>

I run the data science degree apprenticeship at BPP, so people tend to assume my favourite conversations are about models. They're usually about the other thing.

<figure class="de-story-depth">
  <div class="de-story-depth__above">
    <p class="de-story-depth__label">The story they tell</p>
    <ul>
      <li>Which model</li>
      <li>How clever</li>
      <li>How fast the vendor said it was</li>
    </ul>
  </div>
  <div class="de-story-depth__below">
    <p class="de-story-depth__label">The story underneath</p>
    <strong>Data</strong>
  </div>
  <figcaption>When someone tells me about an AI project that worked, or one that more likely didn't, the story they tell is a story about a model. The story underneath is nearly always a story about data.</figcaption>
</figure>

An MIT study made headlines last summer with a stark version of this pattern: across hundreds of enterprise deployments, roughly 95% of generative AI pilots were delivering no measurable return.

<figure class="de-pilot-grid">
  <div class="de-pilot-grid__grid" aria-hidden="true">
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
    <i></i><i></i><i></i><i></i><i></i><b></b><b></b><b></b><b></b><b></b>
  </div>
  <div class="de-pilot-grid__key">
    <p class="de-pilot-grid__stat"><strong>Roughly 95%</strong><span>of generative AI pilots delivering no measurable return</span></p>
    <p class="de-pilot-grid__success"><strong>The successes</strong><span>powered by the same models</span></p>
  </div>
</figure>

The number travelled widely; the diagnosis underneath it travelled less well. The failing projects weren't failing because the models were weak: the same models were powering the successes. They were failing in the gap between a polished demo and a specific organisation's messy, particular, half-documented reality.

<p class="de-article-interjection">That gap is already known: it's data.</p>

## The demo and the Monday morning

A demo is a controlled experiment with the controls hidden. The examples are clean and typical. The questions have answers. Everything the system needs to know is present, spelled correctly, and in the expected column.

Monday morning is different. Monday morning has the customer record with the postcode in the name field, the legacy system that logs times in three formats, the "temporary" spreadsheet from 2019 that an entire process still depends on, and the category codes whose meanings changed after the reorganisation without anyone updating the data.

<figure class="de-messy-data">
  <div class="de-messy-data__sheet is-demo">
    <p class="de-messy-data__tab">demo_examples.xlsx</p>
    <table>
      <thead><tr><th>Customer</th><th>Logged</th><th>Category</th></tr></thead>
      <tbody>
        <tr><td>Priya Shah</td><td>09:14</td><td>Billing</td></tr>
        <tr><td>Tom Reid</td><td>09:32</td><td>Delivery</td></tr>
        <tr><td>Ana Costa</td><td>10:05</td><td>Returns</td></tr>
      </tbody>
    </table>
    <p class="de-messy-data__verdict">Present, spelled correctly, in the expected column</p>
  </div>
  <div class="de-messy-data__sheet is-monday">
    <p class="de-messy-data__tab">temporary_2019.xlsx <b>3</b></p>
    <table>
      <thead><tr><th>Customer</th><th>Logged</th><th>Category</th></tr></thead>
      <tbody>
        <tr><td class="is-flagged">SW1A 1AA <b>1</b></td><td class="is-flagged">09:14 <b>2</b></td><td class="is-flagged">C7 <b>4</b></td></tr>
        <tr><td>T. Reid</td><td class="is-flagged">9.32am</td><td>C7</td></tr>
        <tr><td>ANA COSTA</td><td class="is-flagged">1005</td><td>C3</td></tr>
      </tbody>
    </table>
    <ol class="de-messy-data__notes">
      <li>The postcode in the name field</li>
      <li>A legacy system that logs times in three formats</li>
      <li>The "temporary" spreadsheet from 2019 an entire process still depends on</li>
      <li>Category codes whose meanings changed after the reorganisation</li>
    </ol>
  </div>
  <figcaption>An illustration of the same records on demo day and on Monday morning.</figcaption>
</figure>

None of this is unusual. It is what real organisational data looks like, everywhere. A system that dazzled on curated examples now has to work on *your* examples, and nobody has checked whether the two resemble each other.

<aside class="de-shift-term">
  <div>
    <strong>Key term: distribution shift</strong>
    <p>A system trained or demonstrated on one kind of data will degrade when the data it meets in practice differs, e.g. different customers, different formats, different time periods, different edge cases. The model hasn't changed. The world it was built for has.</p>
  </div>
  <svg class="de-shift-term__chart" viewBox="0 0 240 130" role="img" aria-label="Two curves: the data a system was demonstrated on, and the data it meets in practice, shifted to the right">
    <path class="de-shift-term__axis" d="M10 110 H230" />
    <path class="de-shift-term__demo" d="M10 110 C 50 110, 60 22, 90 22 C 120 22, 130 110, 170 110" />
    <text class="de-shift-term__label de-shift-term__label--demo" x="90" y="14" text-anchor="middle">Demonstrated on</text>
    <g class="de-shift-term__shifted">
      <path class="de-shift-term__real" d="M60 110 C 100 110, 115 40, 145 40 C 175 40, 190 110, 230 110" />
      <text class="de-shift-term__label de-shift-term__label--real" x="160" y="32" text-anchor="start">Meets in practice</text>
    </g>
  </svg>
</aside>

This is the first of the two questions that decide an AI project, and it needs asking before any contract is signed.

<figure class="de-question-card">
  <p class="de-question-card__number">Question 1 of 2</p>
  <p class="de-question-card__ask">What does the system actually see?</p>
  <p class="de-question-card__note"><s>In the brochure</s> In your workflow</p>
  <ol class="de-question-card__path">
    <li>Which fields?</li>
    <li>From which systems?</li>
    <li>Entered by whom?</li>
    <li>With what habits and shortcuts?</li>
  </ol>
</figure>

It is a mundane question. It is also, in my experience, the one nobody in the room can answer, because answering it means knowing your data far better than most organisations do.

## "How would we know?"

The second question sounds like philosophy and is actually plumbing.

"It seems good" is not an answer. It's the demo again, running indefinitely, with everyone too busy to look closely. A real answer has parts.

<figure class="de-question-card de-question-card--two">
  <p class="de-question-card__number">Question 2 of 2</p>
  <p class="de-question-card__ask">How would we know it's working here?</p>
  <p class="de-question-card__note"><s>"It seems good"</s> A real answer has parts</p>
  <dl class="de-question-card__parts">
    <div>
      <dt>Success</dt>
      <dd>What does success mean, as a number someone will stand behind?</dd>
    </div>
    <div>
      <dt>Comparison</dt>
      <dd>What did the process achieve <em>before</em>, measured the same way?</dd>
    </div>
    <div class="is-skipped">
      <dt>Fair testing <span>Most often skipped</span></dt>
      <dd>Is the system being judged on cases it hasn't already seen, or is it being marked on its own homework?</dd>
    </div>
  </dl>
</figure>

None of this requires mathematics beyond what any professional can follow. It requires something rarer: the discipline to set the test up *before* falling for the tool, and the confidence to hold a plausible-sounding number to account.

<figure class="de-interrogate">
  <p class="de-interrogate__number" aria-hidden="true">??%</p>
  <p class="de-interrogate__label">A plausible-sounding number</p>
  <ul>
    <li>What was it measured on?</li>
    <li>Compared with what?</li>
    <li>Would that figure survive a different month's data?</li>
  </ul>
</figure>

<figure class="de-own-buy">
  <div class="de-own-buy__receipt">
    <p class="de-own-buy__head">The core idea</p>
    <dl>
      <div><dt>The model</dt><dd>The part you buy</dd></div>
      <div class="is-owned"><dt>The data</dt><dd>Already yours</dd></div>
      <div class="is-owned"><dt>The evaluation</dt><dd>Already yours</dd></div>
    </dl>
    <p class="de-own-buy__total"><span>Decides the outcome</span><strong>The data and the evaluation</strong></p>
  </div>
  <figcaption>The model is the part you buy. The data and the evaluation are the parts you already own, and they are the parts that decide the outcome.</figcaption>
</figure>

<section class="de-pause">
  <p class="de-pause__kicker">Pause for a moment</p>
  <p class="de-pause__prompt">Think of one number your team currently treats as a fact.</p>
  <ul class="de-pause__examples">
    <li>A conversion rate</li>
    <li>An accuracy figure</li>
    <li>A satisfaction score</li>
  </ul>
  <div class="de-article-poll" data-article-poll aria-label="Quick poll">
    <p class="de-article-poll__question">Do you know how it was measured, on what data, and against what comparison?</p>
    <div class="de-article-poll__choices">
      <button type="button" class="de-article-poll__choice" data-poll-choice aria-pressed="false" data-feedback="Then you already have the habit Matthew describes: knowing, of any number that matters, where it came from and why you should believe it.">Yes, all three</button>
      <button type="button" class="de-article-poll__choice" data-poll-choice aria-pressed="false" data-feedback="That's not a personal failing. It's the normal condition of most workplaces, and the condition an AI deployment inherits.">Not all of it</button>
    </div>
    <p class="de-article-poll__feedback" data-poll-feedback hidden></p>
  </div>
</section>

## The skill hiding under the strategy

Notice what the two questions have in common. Neither is about artificial intelligence.

<figure class="de-habit-map">
  <div class="de-habit-map__row">
    <p class="de-habit-map__q">What does the system see?</p>
    <div class="de-habit-map__habit">
      <span>A question about</span>
      <ol class="de-habit-map__pipe">
        <li>How data is collected</li>
        <li>Joined</li>
        <li>Cleaned</li>
      </ol>
      <p class="de-habit-map__lost">and what gets lost at each step</p>
    </div>
  </div>
  <div class="de-habit-map__row">
    <p class="de-habit-map__q">How would we know it works?</p>
    <div class="de-habit-map__habit">
      <span>A question about</span>
      <ul class="de-habit-map__chips">
        <li>Measurement</li>
        <li>Comparison</li>
        <li>Fair testing</li>
      </ul>
    </div>
  </div>
  <figcaption>These are the working habits of data science, being applied to someone else's product rather than your own model.</figcaption>
</figure>

Which is why I've come to think the AI wave has inverted the usual careers advice. The instinct is that AI arriving means everyone must learn to build AI. But most organisations will build very little; they will buy, configure, and connect.

What they cannot buy is the ability to look at their own data and their own numbers with informed scepticism.

<figure class="de-cant-buy">
  <div class="de-cant-buy__shelf">
    <p class="de-cant-buy__label">What most organisations will do</p>
    <ul>
      <li>Buy</li>
      <li>Configure</li>
      <li>Connect</li>
    </ul>
  </div>
  <div class="de-cant-buy__inhouse">
    <p class="de-cant-buy__label">What they cannot buy</p>
    <ul>
      <li>Framing a fuzzy ambition as something measurable</li>
      <li>Knowing what a sample can and cannot tell you</li>
      <li>Designing a test the tool can genuinely fail</li>
    </ul>
  </div>
  <figcaption>Those capabilities have to live in-house, in people who know the organisation, because the data they interrogate is the organisation.</figcaption>
</figure>

On the [Level 6 Data Scientist degree apprenticeship](https://www.bpp.com/data-and-analytics/apprenticeships/data-scientist), that is the substance of what apprentices practise. Not on tidy classroom datasets but on their own employer's data, with all its 2019 spreadsheets intact. The modelling is the visible part of the curriculum. The durable part is the habit of asking, of any number that matters:

<p class="de-article-interjection">Where did you come from, and why should I believe you?</p>

## Everyone has the same models now

Here is the strategic version of the argument, for anyone building a business case. The frontier models are converging into utilities: every organisation, including your competitors, can rent the same intelligence for the same monthly fee. When a capability is available to everyone, it stops being an advantage, just the way "having a website" stopped being an advantage around 2003.

<figure class="de-same-models">
  <div class="de-same-models__org is-yours">
    <p class="de-same-models__name">Your organisation</p>
    <p class="de-same-models__model">Rented model <span>Same monthly fee</span></p>
    <p class="de-same-models__data">Your data <span>Customers, operations, decisions</span></p>
    <p class="de-same-models__people">The people who understand it</p>
  </div>
  <div class="de-same-models__org">
    <p class="de-same-models__name">Competitor</p>
    <p class="de-same-models__model">Rented model <span>Same monthly fee</span></p>
    <p class="de-same-models__data is-locked">Your data <span>Not available to rent</span></p>
  </div>
  <div class="de-same-models__org">
    <p class="de-same-models__name">Competitor</p>
    <p class="de-same-models__model">Rented model <span>Same monthly fee</span></p>
    <p class="de-same-models__data is-locked">Your data <span>Not available to rent</span></p>
  </div>
</figure>

What is not available to everyone is your data: the record of your customers, operations, and decisions that no competitor can rent, and the people who understand it well enough to connect it, properly evaluated, to the rented intelligence. The organisations pulling ahead in that MIT study weren't the ones with secret models. They were the ones that had done the unglamorous work on the parts they owned.

<section class="de-article-close-panel">
  <div>
    <p class="de-kicker">The two questions</p>
    <h2>Ask what the system sees. Ask how you'd know.</h2>
    <p>The pilots will keep coming, and the demos will keep being impressive; that much is out of your hands. The two questions are not.</p>
  </div>
  <aside>
    <h3>Who your AI strategy depends on</h3>
    <p>Whoever in your organisation can answer them (whatever their job title currently says) is the person your AI strategy actually depends on.</p>
  </aside>
</section>

{{ discussion_box(page) }}

{{ related_reading(page) }}
