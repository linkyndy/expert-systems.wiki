# Implementation

The following explains how was this expert system designed and how is it working in order to suggest you a programming language.

-----

The expert system has a large knowledge base, composed of four parts:

* Rules

  are used to build the complex tree of questions and branches; each rule is defined from bottom to top, from suggested language to the root of the tree, using **backwards-chaining**:

  ```prolog
  language(python) :-
    why(i_dont_know).
  language(java) :-
    why(make_money),
    which_platform(doesn_t_matter).
  ```

* Questions

  are the human-readable questions, as presented to the end user:

  ```prolog
  question(why) :-
    write('Why do you want to learn programming?'), nl.
  question(which_platform) :-
    write('Which platform/field?'), nl.
  ```

* Answers

  are the human-readable answers, as presented to the end user:

  ```prolog
  answer(make_money) :-
    write('Make money').
  answer(just_for_fun) :-
    write('Just for fun').
  ```

* Languages

  are the human-readable language descriptions, as presented to the end user:

  ```prolog
  describe(python) :-
    write('Python'), nl,
    write('Widely regarded as the best programming language for beginners'), nl,
    write('Easiest to learn').
  ```

The rest of the code base consists of glue parts, things that stick everything together and provide a frienddly user interface.

Progress throughout the quiz is stored as dynamic facts, using `asserta(progress(Question, Answer))`.

For each rule, we check if we have an answer for the current question. If there is one, we move to the next question in the rule. If not, we show the question to the user and await feedback from him.

When a question is asked, a list of answers is presented to the user, together with their corresponding index in the answer list. This was done in order to simplify how a user selects the desired answer. So, in order to compute the exact answer, we take the number submitted by the user, loop to the list of answers, pick the one corresponding to the given index, then save it to the quiz progress. If the answer matches the current question's answer, we move forward; else, we fail the current rule and move to the next one.

The expert system stops when it finds a rule that matches all answers provided by the user. It ends by displaying a programming language and `true`. If some error occurs (an incorrect or invalid index is provided), the script returns `false` together with an error.