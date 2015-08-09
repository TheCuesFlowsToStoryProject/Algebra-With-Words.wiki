The role of words in design,development and use of  software applications is so enormous that we hardly notice them ;just like the foot prints on the sands on the sea side they take the shape of our desire,design and actions and then they silently disappear in the sea of the words we live in. Words remain invisible and encrypted in codes though out software development life cycle .
Hidden in software codes the words move through the context,  fabric and life blood of modern society where they shape our designs and  emotions and specially through software applications,computational resources, words plays the role of the navigator in the emotional sea of semantics or meaning. Is it possible the words in the software  life blood can be re rejuvenated and given the special role they play in maintaining daily .contexts of human interactions ? Is it possible URL s are nothing but the pre cursor to  this dancing footprints of words ? Can we imagine a sequences of phrases separated by line breaks as poetry as precursors of the URL to come ? But why any one will call or use a poetry as URL ?

I believe the software is on the verge of taking a big leap towards reinstalling the context, meaning in social interaction by the recognition of words role in different contexts based on a book of convention like our age old dictionary which is not capable of handling context. Unlike our traditional dictionary our new book of conventions will be full of contexts that we are used to by our own culture and life style; such contexts will be expressed through planned placement of words and phrases in sequence with dots.

The Cues Flows Story

We can define  a domain of a subject matter to be a collection of words  which exist in the domain mainly in two forms : one is as an expression of an affirmation and declaration of fact -and in doing that  holds a certain tension and context in our mind  and the other kind of words in the domain which represents a resolution, expresses certain relation between them and releases the tension between the words. The first kind of words which holds other words together is referred as Cue words and the second kind of words are referred to as flow words.

We shall build an algebra between two kinds of words to make ourselves ,specially the software developers and content makers  around the world more  adept at dealing with the subject matter of their expertise.

As we know algebra need symbols and operations and results. Lucky for  us we have all that in our software development arsenal. However because we are setting this algebra to be a valid algebra for any kind of programming language we shall pick the operator to be generic and powerful.

 

Both the above kinds of words can be represented by the dot notation. Some resolution would require some computation involving the words in the domain. We take the dot notation as an operator between words and dot can be used as an operator in an algebra working on the collection of words in the Domain and Words can be arranged in a sequence  by the following rules of algebra:

1.A dot operator creates a context from the word on the left and a membership for the word on the right i.e. the word on the right belongs to the context defined by the word on the left.

2. We can extend the concept of context as iterative context within context by repeating the dot notations on the left of a word.

3. Two or more words separated by dots can create a a Cue for the word at the end but one of the sequence. The whole sequence is called a flow .

4. A flow results in a resolution placed on the right of the equal sign. the Sydney.west.20k.Paramatta.riverside =way to happy circus.

5. A sequence of dot operation creates a flow  and give the result on the right as a resolution . In the Algebra only flows that are  equal to a resolution on the right are  taken as a valid flow.

6.Any cue represents a set of words at the end of a sequence of words. Two cues may have same set of words. a cue's s children can not be a cue with any words common in the first cue. This last rule ensures any cue is reachable through a unique sequence of words 

7. In a cue some words are reserved eg 'value','function' are two words within a cue,'value'  carries the value of the cue word, and word 'function'  holds a function  that can modify only words within that cue.

 The above rule essentially defines a language based on a dictionary of Cues; I refer to this language as UCL [Unified Context Language ] .

In project TheCuesFlowStory we develop an algebra supported by javascripts to create domains and systems where words interact to give all  structures and  resolutions for the domain and hold the relationship of the words in the domains described by the above rules. The project will also develop a C++ library that can hold the infrastructure that will allow any programming language be used to write those functions within a cue and coexist in the domain interaction.

The above rules with words allows us to build much richer senses in terms of  Cue sense and flow sense.

As an individual participating in this interaction of words , we are constantly playing with 'cues' of words  reflecting the context we are in. Perhaps reflecting the  enormous variety of connections in our brain ,a collection of words works well to bring into our mind  to land us in to  a particular context . In fact contexts are the binding force in any society and interaction;contexts  tell the coffee shop owner that I want a flat white  made for me by my mere utterance of the word "flat white" with may be, another word "please" in front of the counter , in the  contexts of a comedy show our lazy mind  laugh in an odd joke in a stand up comedy without thinking too much about any political correctness of it In any situation words bring us contexts in two ways. They can make a us aware of a situation as a flow of things happening at certain point in time ,like we are in an flight,we are in a morning walk, we are attending my friend's  dinner party etc. and they also  make us act appropriately in a situation by bringing our focus into the action in hand , like when  we turn on reading light in the air craft, we are using our focus, when we say good morning to a passer by during our morning walk we are using our focus, when we pour down a glass of wine for the person sitting next in the dinner table we use our focus.

Thus as we  use words in daily life, we feel the words in two senses. Thee two senses ,compliment each other to make our context right and to make the words suitable to express the context and subject matter. I call these senses as flow sense and cue sense. These two senses are as if the coordinate of our actions in a situation.

Flow sense allows us to see a sequence of individual scenes  arriving at a certain goal scene. It is the flow sense that allows a programmer to draw  a state sequence diagram  that joins a sequence of states within a program to come to certain end state.

Cue sense allows us to bring in right words to expand a context's details just like a performer in a stage use the cue words to fill in the details in a dialogue, cue words drives  us to build  a cohesion, just like in a  module in a program brings together some cohesive binding between the variables  or objects in the  module, cohesion within the cue senses allows us to act appropriately in a certain flow.

Once we recognize these two senses carried by words, we can see an algebra unfolding with the senses  in our mind .In fact this algebra is so ubiquitous,underlying any programming language it is easy to miss them.

The aim of this project is to provide the resources to extend this algebra of words in any programming language and enable building domains and systems around the collection of domain words.

Any cue represents a sequence of words. two cues may have same set of words. a cue's children can not be a cue with any words common in the first cue; this I shall refer to as the Cue exclusion principle and is quite important for UCL to work for defining not only context but also  a scope of computation.

The resolution can be used as a regular word in the left operations  and thus the algebra creates all the resolutions in the domain or subject matter.

 