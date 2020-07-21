Code review is, hopefully, part of each development process for any organization. 
Integrating some security elements in code review can prevent a lot of vulnerabilities.
In this session we will review code, repair the ugly and create the good.

One of the goals of regular code review is to fix mistakes, improve code quality and identify missing best practices. Security code review adds the spotting of missing secure coding practices. These are also known as software defences or countermeasures (in Threat Modelling). 

Next we will go through some of the most important secure practices in coding.

## Secure by Design

## Keep Security Simple

Keep it simple: small footprint, few dependencies, no fancy hacks.

Complexity makes security easy to ignore and fail. If there are too many separate tools and processes included in properly securing a function, they won’t all be followed
* Reuse components that you know to be trusted.
* Avoid complex architecture and coding with double negatives.

## Defense in Depth

While we’re making security as simple as possible, we need to practice ‘defense in depth’, too. 
It’s a balance that needs to be weighed by the various risks posed.
The principle of defense in depth is all about structuring our defense in multiple layers in order to minimize the number of holes in our application (attack surface).

The idea behind defense in depth is that if one security layer fails, another one will be there to stand against subsequent attacks which passed through the cracks of the first layer. How many layers and which tools are required are different from case to case.

## Threat Modelling

## Least Privilege

## Avoid Security by Obscurity

## Fail Securely

## Positive Security