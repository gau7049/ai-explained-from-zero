# What is AI, Really? (script)

## The question

Someone types: Plan a three-day trip to Goa on a student budget.
In seconds, a computer writes a full plan, day by day.
But this computer has never been to Goa. It has never eaten a meal.
So how did it know?
By the end of this video, you'll know.

## Welcome

Hi everyone, I'm Gautam, a software engineer with about two years in the industry.
When I started, AI confused me too.
Explanations were either full of math or too shallow.
So this is the series I wish I'd had: AI Explained From Zero.
No complicated math, no coding, just simple language and real examples.
Today: what AI is, how machines learn, how the big terms connect,
and what AI cannot do. Let's begin.

## What is AI?

First, what is intelligence? Think about a normal day.
You recognize a friend's face.
You understand what your mother says, even when she's shouting from the kitchen.
You decide which road to take. And you learn from your mistakes.
Recognizing, understanding, deciding, learning.
For a long time, computers could only follow exact instructions.
Very fast, but very obedient.
Artificial intelligence tries to change that.
Artificial intelligence is the field of building computer systems
that can do tasks that normally need human intelligence,
such as recognizing images, understanding language and making decisions.
Notice that AI is a field, not one robot or one app.
And a calculator is not AI, because it follows a fixed recipe.
AI is for tasks where nobody can easily write that recipe.

## AI around you

You've probably used AI today without noticing.
Face unlock recognizes you.
Your email catches spam.
YouTube predicts what you'll watch.
Maps guesses the traffic.
Your keyboard suggests the next word.
But how do you teach a machine to recognize a face?
Let's try something simpler: a cat.

## Writing rules

Write instructions so a computer can look at any photo and say: cat, or not cat.
Easy? A cat has four legs, fur, pointy ears and whiskers.
Now here's a dog. Four legs, fur, pointy ears, whiskers.
Our program says cat. Wrong.
So we add more rules. Then comes a cat curled up asleep, with no legs visible.
Not a cat, says the program. Wrong again.
A cat in the dark, a cartoon cat, a cat behind a sofa. Every photo breaks a rule.
Early AI often worked this way. It did well where rules are clear:
in 1997, IBM's Deep Blue beat world chess champion Garry Kasparov.
But for faces, voices and cats, nobody could write enough rules.
So researchers asked: what if we just show the computer cats?

## Machine learning

Nobody gives a small child a rule book for cats.
The child sees a cat and hears “cat”, sees a dog and hears “dog”.
After enough examples, something clicks.
Machine learning is a way of building AI where the computer learns patterns from examples,
instead of following rules a programmer wrote by hand.
We collect thousands of photos, each marked cat or not cat.
At first the computer guesses randomly.
Every time it's wrong, it adjusts itself a tiny bit, until it finds patterns on its own.
Four words to remember. Data: the examples, here the photos.
Label: the right answer on each one.
Training: learning from the data.
Model: what you get at the end, a learned recipe for spotting cats.
Give it a new photo, and it makes a prediction.

## The big flip

This is the most important idea today.
In traditional programming, you give the computer rules and data, and it gives you answers.
In machine learning, you give it data and answers, and it figures out the rules.
Rules in, answers out, becomes answers in, rules out.

## Deep learning

To a computer, a photo is just millions of tiny coloured dots called pixels,
and each dot is a few numbers. Finding a cat in all those numbers is hard.
Deep learning is a type of machine learning that uses neural networks with many layers
to learn complex patterns, like those in images, sound and language.
A neural network is loosely inspired by the brain: lots of small units connected together.
The first layers notice edges. The next combine them into curves and corners.
Then come ears, eyes and a nose.
The last layers put it together: that's a cat face.
Nobody programs these layers. The network learns them during training.
And deep just means many layers.

## Generative AI

So far we've asked, is this a cat?
But what if you say, draw me a cat wearing sunglasses?
Now the AI isn't recognizing. It's creating.
Generative AI is AI that creates new content, such as text, images, audio or code,
based on patterns it learned from huge numbers of examples.
A model that has studied millions of cat pictures knows what cats tend to look like,
so it can produce a new one.
A model that has read enormous amounts of text knows how words tend to follow each other.
That is a large language model, or LLM:
a generative AI trained on huge amounts of text to predict the next word.
ChatGPT and Claude are built on LLMs.
That answers our Goa question. The chatbot never went there,
but it learned from text written by people who did, and builds the plan one word at a time.

## The AI map

Here's the whole map.
AI is the big circle, and even our rule book counts.
Inside it is machine learning.
Inside that is deep learning.
And inside that is generative AI, where ChatGPT and Claude live.
All generative AI is AI, but not all AI is generative. Take a screenshot.

## Narrow AI and AGI

Is AI smarter than us?
Most AI today is narrow AI, built for a specific task or a limited set of tasks.
A chess engine can beat any human, but can't tell you if a photo has a cat.
Chatbots are much broader, yet still make surprising mistakes.
Artificial general intelligence, or AGI, is a hypothetical AI
that could learn and do any intellectual task a human can.
It does not exist yet, and experts disagree on when, or whether, it will.

## Four myths

Four quick myths.
One: AI thinks like a human.
Today's AI finds patterns at huge scale, and works very differently from your brain.
Two: AI is always right.
It can sound confident and be completely wrong. That's called hallucination, so check important facts.
Three: AI is brand new.
The name was proposed for a Dartmouth workshop held in 1956.
What's new is the data and computing power.
Four: AI is one thing. It's a whole field with many techniques.

## Recap

Quick recap. AI does tasks that need human intelligence.
Machines learn from examples.
Deep learning and generative AI are circles inside machine learning.
ChatGPT and Claude are LLMs.
And AI isn't always right.
Now a common interview question:
what's the difference between AI, machine learning and deep learning?
AI is the broad field of making computers do tasks that need human intelligence.
Machine learning is one way to build AI,
where the system learns patterns from data instead of hand-written rules.
Deep learning is machine learning with many-layered neural networks,
and works especially well for images, speech and text.

## Next lecture

Next lecture, we'll teach our cat detector to actually learn, with zero math.
Free notes are linked in the description.
Subscribe so you don't miss it. See you there.
