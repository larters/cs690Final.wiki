Welcome to the cs690Final wiki!

here is the assigned scenario:

# **Scenario: A Day in the Life of Zoe**

> Morning 

> Zoe pours herself a coffee and opens the fridge. It’s filled with ingredients she bought over the weekend, but nothing is prepped. “What am I even making for lunch today?” she wonders. She grabs an apple, knowing she’ll need something more substantial later. 

> Late Morning 

> At work, Zoe chats with her coworker Lucas, who shares his meal prep strategy. “I plan all my meals for the week on Sunday,” he says. “It saves me so much time and keeps me from eating out.” Zoe nods, thinking it sounds like a great idea, but she doesn’t know where to start. 

> Lunch 

> Zoe grabs takeout during lunch, despite her promise to herself to eat more home-cooked meals. “I have everything I need at home,” she mutters, “but I didn’t plan anything ahead.” 

> Afternoon 

> On the way home, Zoe stops at the grocery store to grab a few snacks. Standing in the aisle, she realizes she doesn’t even know what ingredients she already has at home. “I think I have chicken,” she says, “but do I have rice?” 

> Evening 

> Back home, Zoe scrolls through a recipe blog for inspiration. She saves a few recipes but knows she’ll forget about them unless she writes them down. “I need a better way to plan my meals and track what I have,” she thinks, jotting down ideas in her notebook. 


# Business requirement 
to create an application to help Zoe to track what is available in fridge, remember recipes and plan meal.

# Use Cases
* UC1:Zoe buy new food and keep in fridge
* * [FR1:fridge shall be able to keep track what is available](https://github.com/larters/cs690Final/issues/1)
* * [FR3:fridge shall be able to add ingredients](https://github.com/larters/cs690Final/issues/3)

* UC2:Zoe eat some food from fridge as snack(or remove because of expiration)
* * [FR4:fridge shall be able to remove ingredients ](https://github.com/larters/cs690Final/issues/4)
* * [FR8:fridge shall provide list of current inventory](https://github.com/larters/cs690Final/issues/9)

* UC3:Zoe find new recipe
* * [FR2:recipe book shall keep recipes](https://github.com/larters/cs690Final/issues/2)
* * [FR5:recipe book shall be able to add new recipe](https://github.com/larters/cs690Final/issues/5)


* UC4:Zoe remove old recipe, when not used any more
* * [FR6:recipe book shall be able to remove old recipe](https://github.com/larters/cs690Final/issues/6)
* * [FR9:list all learned recipes ](https://github.com/larters/cs690Final/issues/10)

* UC5:Zoe request meal plan from recipe book
* * [FR9:list all learned recipes ](https://github.com/larters/cs690Final/issues/10)
* * [FR7:meal plan shall be auto-generated based on what is available in fridge, using recipe from recipe book ](https://github.com/larters/cs690Final/issues/7)

* UC6:Zoe cooked one recipe(consumed ingredients)
* * [FR9:list all learned recipes ](https://github.com/larters/cs690Final/issues/10)
* * [FR10:cooked following one recipe](https://github.com/larters/cs690Final/issues/11)

# Non-functional requirements (NFR)
* * [NF1:all result shall be provided within one second](https://github.com/larters/cs690Final/issues/8)
* * [NF2:intuitive menu ](https://github.com/larters/cs690Final/issues/12)

# Constraints

    These are the hard constraints of the project. 

        The UI will be console-based.

        You have to use dotnet latest version (10 currently)


# Prioritization
> the highest priority is too keep info, about available ingredients and learned recipe, which will be kept in local files so you can access whenever you start the application.
> also the biggest headache is planning, so automatically provide meal plan will be very valuable for customer.
> as the mid priority is to add/remove for managing data.


# Prototype
<img width="1067" height="484" alt="image" src="https://github.com/user-attachments/assets/61d01160-50b8-4bee-8aba-4b29aa116998" />
