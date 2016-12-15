_Before you get started, you do not need to be an expert interviewer to do this. You can set this expectation with your interviewee. If their solution doesn't make sense to you, it won't make sense to a real interviewer. Mock interviews are not solely for checking coding proficiency. They are also responsible for being clear communicators and polite individuals. If you need questions, [here](https://github.com/IllinoisWCS/wcs-wiki/wiki/Mock-Interview-Questions). If you need answers, just google it, the questions are generic enough._

##Step 1: Find a question that you yourself know how to solve or have some solution on hand.

The office has multiple copies of Cracking the Coding Interview which it itself has 150+ interview questions and solutions + hints (maybe, some older versions don’t have hints). If you know a question you’ve been asked before and the solution you came up with, you can definitely draw upon that to help. 

Ask the person what their experience level is with technical interviews. Try to pick a question that will accurately reflect that experience.  


##Step 2: Go to the conference room. Make sure the markers write well. Set the expectations.*


We do 45 minutes with one coding question, and then feedback at the end. It should take an hour at most. It can either be a whiteboard question or a coding pad question, in which case, to best mimic the later, use codeshare.io. The only thing missing from codeshare is that you won’t be able to compile or run the code, but very, very few companies have this expectation anyway. 


##Step 3: Ask the question with the expected input and expected output and a simple example, but don’t give all the details just yet.


It is an expectation of the interviewee to ask you follow-up questions. Keep an eye on this observation.


Example.  
> “You’re given a number. Please output its string name. For example, 123 should output “One Hundred Twenty Three”.”


> “Am I allowed to assume that we won’t deal with floats / decimals?”


> “Yea, let’s do integers just for now.”


> “Do I have to take into account negative integers?”


> “Yes.”


> “Ok, am I allowed to assume we’re staying within 32-bit integers?”


> “Sure, the maximum power of 10 you’ll have to take into consideration is 9”.  


> Not bad eh? This person now has all of the information they need to get started. 


##Step 4: Some hints / guiding questions to give if the person is visibly struggling or has turned to you for advice.**

Ok, so I see you’re using [X data structure] or [X algorithm]. What about [Y]?
What is the main blocker you’re seeing right now with your algorithm? Let’s brainstorm together how to get around that (reference solution and try not to give answer too quickly). 
Are there some common algorithms that you can think of that can help solve this question better than the naive way / brute-force way? 

A lot of these questions will be situation dependent. Try your best not to give the answer right away, but if they are visibly going in the wrong direction from the suggested solutions, definitely try and step in. 

##Step 5: Some follow-up questions to use when appropriate. The first two can always be asked.**

* What is the runtime and space of your algorithm? 

* Are there any optimizations you can make? 

* What made you choose [X data structure]? 

* I see that you’ve used recursion. What are ways to optimize recursion? [e.g. dynamic programming, recommended for more advanced interviewers] 


##Step 6: Feedback and things to look out for**

* Did this person ask any questions at the beginning to clarify the question? Were there any questions you felt that were asked in the middle of coding that could’ve been asked at the beginning? Tell them that. 

* Did the person walk through their thought process before starting to code? Did the person indicate that they were going to do some psuedocode first? This is good unless the person spent, in your opinion, way too long on psuedocode. If they spent way too long, then that usually is a red flag that they are weak on the actual programming constructs needed to get from psuedocode to actual code. 

* Did the person jump straight into coding and seemed disorganized during the process? Usually a red flag. It’s helpful to articulate the thought process. Comment if you feel so.

* Did the person not test after they coded? Red flag! It’s a good tip to initiate testing their function to you. If they don’t do this, kinda prompt them to walk through the solution / some test cases with you. Then say this. 

* Did the person talk you through their thought process during their coding / follow-up gracefully when they (or you) spotted bugs? This is important. We can’t read minds. 

* What can the person improve on in terms of knowledge? If they lacked some knowledge in a data structure that would’ve optimized the solution better, do say so. 


