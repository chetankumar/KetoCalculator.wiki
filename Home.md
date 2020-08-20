Welcome to the KetoCalculator wiki!

# Overview

## Keto Diet Fundamentals

The user consumes a total of calories which is in deficit to what his calorie expenditure is, for weight loss.
Keto diet provides the calories through a particular distribution of Proteins, Fats, and Carbs.  

The Typical Distribution would look like:  
* Protein : 35%
* Fat     : 60%
* Carbs   : 5%

This does not encompass the other crucial dietary requirements. 

In addition to the Major Macros (Protein, Fat, Carbs), we have omega-3 requirements, we have vitamin requirements, as well as other crucial minor macros. For this reason, Keto Diet recommends certain food groups to be considered during meal planning. It recommends that the diet be a mix of meats, nuts, vegetables, and fats like butter and cream.

Optimizing a user's meal plan requires a fine balancing act between choosing the right food ingredients, and planning them around recipes that are constrained by specific ratios of ingredients. 

This creates a huge amount of guesswork for the meal planner, and unoptimized implementation of the meal plan, which leads to deficits and overflows, which then leads to inconsistent results, and eventually, failure. 

## Purpose

Our purpose ultimately is to design a tool, that can calculate the calorie requirements, reduce it by the target deficit, and then calculate the ideal amounts of protein, fats, and carbs to intake.  

At the next step, the tool will calculate the amounts of various food-types preferred by the user. For instance, someone may like chicken, eggs, walnuts, almonds, olive oil, and be allergic to shellfish. Another might like Fish, Chia Seeds, Prawns, Coconut oil etc.  

The availability and pricing of ingredients may vary for different users, hence some preferences may be a result of harder constraints.  

Ultimately, the user will provide a list of common, edible, and preferred ingredients to choose from. The tool will then try to optimize the amounts to be consumed per day.

## Constraints

Our numerical solver can optimize the food amounts to very precise, though arbitrary numbers. There are constraints around these amounts, which the solver will need to account for.

### A Balanced ratio of food-types
Every food group has a theoretical maximum as its consumption limit. As an illustration, let's assume it's possible to complete a keto meal with around 300 grams of nuts and 10 grams of chicken. But just having an enormous amount of nuts, and very little amounts of other food-types may neither be healthy nor be palatable for the user, and not to say impractical! How would you cook just 10 grams of chicken?  

In addition, for every user, there may be health concerns like type-2 diabetes, which would make nuts bad even in relative moderation, and would only be allowed in smaller quantities.

### Unit of measurement constraints
Even if we have a balanced mix of food, and an optimized meal plan calls for 254.67 grams of eggs, how would you split the final egg to reach the precise quantity? Would you waste a perfectly good egg, only to use 3.45 grams and discard the rest? What about 2.3 grams of tomato? or just 13 grams of a bread slice?  
It is not natural for recipe planners to have precise weight or volume-based measurements for every ingredient. Sometimes the recipe may call for just 2 eggs and a finely chopped tomato.


[Keto Calculator](Keto-Calculator)
