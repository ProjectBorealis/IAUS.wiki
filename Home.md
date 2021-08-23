This document will cover the overall design of the AI system used in Project Borealis. The first section briefly explains the necessary theory behind the AI system and provides different in-depth learning resources. The second section presents an overview on the AI system and how to tune its parameters. Finally, the last section explains how to implement new "considerations", which determine when behaviors should be executed by the AI system.

## IAUS Overview

Project Borealis' AI system is a custom implementation of the _Infinite Axis Utility System (IAUS)_. IAUS is based on _Utility Theory_, where the basic premise is that AI characters score their possible actions, and pick from the top scoring options. IAUS has three components: _considerations_, _contexts_, and _behaviors_.

A **consideration** takes a single _input_, like self health, and outputs a _score_ using a _response curve_. A **response curve** is a mathematical function, and is the basis of tuning AI in this set up. More detail on response curves will be given in the following section.

A **context** is the target of a behavior. It can be an enemy, neutral, ally, or the AI character itself.

A **behavior** is the routine that the AI character will perform. Each behavior has a list of considerations which are evaluated per context and multiplied together to get the _final score_. The behavior and context combination with the highest final score will be selected. Additionally, the behavior that the AI character is currently performing receives an _inertia bonus_, increasing the score by a constant factor, which prevents flip flopping between behaviors.

For more information about IAUS and Utility Theory, we recommend the following learning resources:

* GDC Vault videos:
  * [Improving AI Decision Modeling Through Utility Theory](https://gdcvault.com/play/1012410/Improving-AI-Decision-Modeling-Through)
  * [Embracing the Dark Art of Mathematical Modeling in AI](https://gdcvault.com/play/1015683/Embracing-the-Dark-Art-of)
  * [Architecture Tricks: Managing Behaviors in Time, Space, and Depth](https://www.gdcvault.com/play/1018040/Architecture-Tricks-Managing-Behaviors-in) [starts at 33:37]
  * [Building a Better Centaur - AI at Massive Scale](https://gdcvault.com/play/1021848/Building-a-Better-Centaur-AI)

You can also read [Dave Mark's blog](http://intrinsicalgorithm.com/IAonAI/) for more insight and info.

* Game AI Pro chapters:
  * [An Introduction to Utility Theory](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter09_An_Introduction_to_Utility_Theory.pdf)
  * [Building Utility Decisions into Your Existing Behavior Tree](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter10_Building_Utility_Decisions_into_Your_Existing_Behavior_Tree.pdf)
  * [Choosing Effective Utility-Based Considerations](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter13_Choosing_Effective_Utility-Based_Considerations.pdf)

* Curvature wiki:
  * [Utility Theory Crash Course](https://github.com/apoch/curvature/wiki/Utility-Theory-Crash-Course)
  * [Behavior Selection](https://github.com/apoch/curvature/wiki/Understanding-Behavior-Selection)
  * [Response Curve Design](https://github.com/apoch/curvature/wiki/Response-Curve-Design)

## IAUS in UE4 Behavior Trees

Project Borealis has a custom implementation of IAUS within UE4's Behavior Tree system. This allows us to easily use the full feature-set of Unreal's AI system, while having the flexibility and expressiveness of a Utility AI system.

As an example, we will look at the Combine Overwatch soldier Behavior Tree, as it covers most of the features of the AI system:

![](https://cdn.discordapp.com/attachments/576269413192302613/843303260910911518/behavior-tree.png)

Note that below the Behavior Tree's root there is a **Utility** node with multiple children representing the different **behaviors** of the AI character (_Retreat_, _Move Closer_, _Throw Grenade_, etc.). Behaviors are composed of decorators representing **considerations**, and the Utility node is charge of evaluating them to determine which behavior should be executed.

The **Target Selector** decorator on the Utility node allows the designer to adjust some parameters of the Utility system:

![](https://cdn.discordapp.com/attachments/576269413192302613/843303299451977738/target-selector-settings.png)

**Inertia Weight:** Currently, this value does not represent actual "inertia" in Utility Theory, but a time duration that limits how often a new behavior should be chosen. In other words, this acts like a cooldown to switch between behaviors. In the future, this will be changed to represent the time duration for the inertia bonus.

**Blackboard Key:** The blackboard key where currently selected context is stored.

Typically, you will not need to change these from their initial set up.

Now, let's look at the _Retreat_ behavior:

![](https://cdn.discordapp.com/attachments/576269413192302613/843303285762031636/retreat-behavior.png)

This is composed of the considerations (decorators) _Target Prioritization_, _Health_, and _Distance_, and a service node that finds a position to cover from attacks. The behavior settings can be configured in the details panel of the "Retreat" node.

![](https://cdn.discordapp.com/attachments/576269413192302613/843303295191089263/retreat-behavior-settings.png)

The _Target flags_ tell which contexts to evaluate this behavior with:
* **Target Self:** the AI character itself.
* **Target Friendly:** characters within the same team or with a friendly relationship to it.
* **Target Neutral:** characters with no relationship to the AI character's own team.
* **Target Hostile:** characters with an enemy relationship to the AI character's own team.

This means that a behavior may have multiple characters to be evaluated with. Therefore, IAUS will select the behavior and context combination with the highest final score.

**Initial Weight:** Determines the starting score to multiply consideration scores by. Essentially, it is a limit to how high this score can go, as 0.95 * 1 * 1 * 1 = 0.95, so even if all considerations have a high score, it will be limited to 0.95.

**Node Name:** The name of the behavior. In this instance, the property can be used to override the default consideration name of “Health” for this consideration type.

Now, let's look at the _Health_ consideration on the _Retreat_ behavior:

![](https://cdn.discordapp.com/attachments/576269413192302613/843303289759072276/retreat-behavior-health.png)
![](https://cdn.discordapp.com/attachments/576269413192302613/843303281237032960/response-curve.png)

In the consideration's details panel, you can see a preview of the current response curve and adjust it:
* The X axis of this curve is the input from _Minimum_ to _Maximum_. Typically, this range is determined automatically by the consideration type, but can be tuned if necessary. Any input outside the range will be clamped to within bounds.
* The Y axis is the output _score_.

There are several response curves to choose from, each with its own settings:

![](https://cdn.discordapp.com/attachments/576269413192302613/843303277117308948/curve-selection.png)

You can drag the parameters around to tune your response curve easily, and see the effect of each adjustment in the preview image.

In this example, _Target Self_ is checked, which is a specific property of the _Health_ consideration. It means that the AI character checks its own health, rather than the context's health. We are scoring high for lower amounts of health, and start to drop off at around 30% health. This means that when the AI character has lower health, the _Retreat_ behavior will be scored higher, and thus may be selected more often.

For more information about response curve design, we recommend the following learning resources:
* [Improving AI Decision Modeling Through Utility Theory](https://gdcvault.com/play/1012410/Improving-AI-Decision-Modeling-Through) [from 10:34 to 16:17]
* [Architecture Tricks: Managing Behaviors in Time, Space, and Depth](https://www.gdcvault.com/play/1018040/Architecture-Tricks-Managing-Behaviors-in) [from 50:36 to 55:15]
* [Choosing Effective Utility-Based Considerations](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter13_Choosing_Effective_Utility-Based_Considerations.pdf)
* [Curvature wiki](https://github.com/apoch/curvature/wiki/Response-Curve-Design)

Finally, you can add new considerations by right clicking the behavior and selecting _"Add Decorator"_. Note that putting decorators that are not considerations does not make sense in the context of IAUS, and may crash the Engine at runtime.

![](https://cdn.discordapp.com/attachments/576269413192302613/843303269060575242/consideration-list.png)

## Implementing Considerations

**Note:** These considerations are not available in the base plugin at this time, but can serve as a basis for your own game.

Implementing new considerations in C++ is the basis of creating new behaviors for our AI characters in Project Borealis. To explain how to do so, we will dissect and analyze the consideration _IsMovementObstructed_, which is used in the Zombie's behavior _Break Obstacle_.

This consideration is defined by the class `UIAUSConsideration_IsMovementObstructed`, and its purpose is to detect if there is a destructible object in front of the AI character obstructing its movement. If that is true, the consideration returns a score based on the normalized distance between the AI character and the object, and also stores the object in a given blackboard key; otherwise, the consideration returns a score of 0.

Let's start by explaining the header file, following a similar order in which things are defined:

Most considerations inherit from `UIAUSAxisInput_Range`. This class provides two float instance variables, _Minimum_ and _Maximum_, which are used to normalize the consideration's input and can be adjusted from the editor. More detail on that will be given at the end of the section. Considerations that do not need such normalization should instead extend the class `UIAUSBTDecorator_Consideration`.

```
#include "IAUS/Public/Considerations/IAUSAxisInput_Range.h"
```

```
UCLASS(Meta = (DisplayName = "Is Movement Obstructed Consideration", Category = "Considerations"))
class PROJECTBOREALIS_API UIAUSConsideration_IsMovementObstructed : public UIAUSAxisInput_Range
{
	...
};
```

A consideration needs a constructor in the following cases:
* It inherits from `UIAUSAxisInput_Range` and has to set a default value for _Minimum_ or _Maximum_, or
* It has `FBlackboardKeySelector` instance variables and it is desired to filter the types of blackboard keys that the user can select from the editor.

```
public:
	UIAUSConsideration_IsMovementObstructed();
```

Then, if the consideration has to write or read values from the blackboard, it is necessary to override the function `InitializeFromAsset` and to declare the required blackboard key selector instance variables of type `FBlackboardKeySelector`.

```
public:
	virtual void InitializeFromAsset(UBehaviorTree& Asset) override;
```

```
private:
	/** Blackboard key where the object obstructing the pawn's movement will be stored */
	UPROPERTY(EditAnywhere, Category = Blackboard)
	FBlackboardKeySelector ObstructingObjectKey;
```

Finally and most importantly, all considerations must override the function `Score` that evaluates the _Context_ passed as parameter and returns an appropriate score.

```
public:
	virtual float Score(const struct FIAUSBehaviorContext& Context) const override;
```

Now let's jump to the implementation file:

The constructor sets the default value of _Maximum_ to 2000. All distance-based considerations in Project Borealis set the default value of _Maximum_ to 2000 (for no reason in particular, I believe), and _Minimum_ is left to 0, but they can be adjusted from the editor if necessary. Both values will be used in the `Score` function to normalize the distance between the AI character and the object obstructing its movement. In addition, the constructor filters the instance variable _ObstructingObjectKey_ so that only blackboard keys of type `APBWorldObjectPhysicsDestructible` can be selected from the editor. Filtering key types is completely optional but is a good practice, specially if the blackboard has a large number of keys.  


```
UIAUSConsideration_IsMovementObstructed::UIAUSConsideration_IsMovementObstructed()
{
	Maximum = 2000.0f;

	ObstructingObjectKey.AddObjectFilter(this, GET_MEMBER_NAME_CHECKED(UIAUSConsideration_IsMovementObstructed, ObstructingObjectKey),
										 APBWorldObjectPhysicsDestructible::StaticClass());
}
```

Then, as the name suggests, the function `InitializeFromAsset` initializes the blackboard keys for its correct use.

```
void UIAUSConsideration_IsMovementObstructed::InitializeFromAsset(UBehaviorTree& Asset)
{
	Super::InitializeFromAsset(Asset);

	const UBlackboardData* const BlackboardData = GetBlackboardAsset();
	if (ensure(BlackboardData))
	{
		ObstructingObjectKey.ResolveSelectedKey(*BlackboardData);
	}
}
```

Finally comes the implementation of the `Score` function, the heart of the consideration.

```
float UIAUSConsideration_IsMovementObstructed::Score(const FIAUSBehaviorContext& Context) const
{
	...
}
```

First, let's take a look a the definition of the _Context_ passed as parameter:

```
struct FIAUSBehaviorContext
{
	class IAUSEvaluator* Evaluator;
	class AActor* Actor;
	class AAIController* AIController;
	float TotalScore;
	int32 BehaviorIndex;
};
```

From all these variables, only _Actor_ and _AIController_ will be used by `Score`. The rest are used by the internal implementation of IAUS and should be disregarded. It is important to understand that _AIController_ is **the controller of the AI character that is executing the Behavior Tree**, while _Actor_ is **the character that IAUS is currently evaluating this behavior with**. In this example, _Break Obstacle_ (the behavior using this consideration) has the flag _Target Hostile_ set, so _Actor_ could be any of the characters with an enemy relationship to the AI character's own team (for example, the player).

It is important to validate the pointers that will be dereferenced inside the function. In particular, `Context.Actor`, `Context.AIController`, `Context.AIController->GetPawn()`, and `GetWorld()` could be invalid during level streaming, and `Context.AIController->GetBlackboardComponent()` could be invalid if the Behavior Tree is corrupted.

```
	const UWorld* const World = GetWorld();
	if (!IsValid(Context.AIController) || !IsValid(World))
	{
		return 0.0f;
	}

	APawn* const Pawn = Context.AIController->GetPawn();
	UBlackboardComponent* const BlackboardComponent = Context.AIController->GetBlackboardComponent();
	if (!IsValid(Pawn) || !IsValid(BlackboardComponent))
	{
		return 0.0f;
	}
```

Without going into unnecessary details, this function does a collision check to find all destructible objects that are in front of the AI character. Then, it does the following:

```
	...

	for (const FOverlapResult& OverlapResult : OverlapResults)
	{
		... // Filter out objects that do not meet certain conditions

		// An obstructing object was found
		BlackboardComponent->SetValueAsObject(ObstructingObjectKey.SelectedKeyName, DestructibleObject);

		const float Input = FVector::Distance(Pawn->GetActorLocation(), DestructibleObject->GetBlastMeshComponent()->GetChunkCenterWorldPosition(0));
		const float Normalized = (Input - Minimum) / (Maximum - Minimum);

		return ResponseCurve->ComputeValue(Normalized);
	}

	BlackboardComponent->SetValueAsObject(ObstructingObjectKey.SelectedKeyName, nullptr);

	return 0.0f;
```

Note that, if an obstructing object is found, it is stored in the blackboard key _ObstructingObjectKey_, the distance between the AI character and the other actor is computed and normalized using _Minimum_ and _Maximum_, and that normalized input is used to compute and return the score using the consideration's response curve. Otherwise, _ObstructingObjectKey_ is emptied and a score of 0 is returned.

## EQS

Finally, let’s look at the EQS service on the _Retreat_ Behavior. 

A _service_ runs while a behavior is active. **EQS** (Environment Query System) is an Unreal Engine 4 system for navigation, which runs a _Query_ on a set of points selected by a _generator_, which is then filtered or scored by _tests_. Typically, you will use this to select an ideal location in the world for the AI to go to. You do not need to use EQS if you’d like to go straight to a known location, like in the case of the zombie, which simply uses a Move To TargetActor node in the behavior routine.

This guide will not cover the system in its entirety, so visit the [EQS documentation](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/ArtificialIntelligence/EQS/) to get more information after this example.

![](https://lh6.googleusercontent.com/g2ZB-HXmOgGyU-YZvzfK3xDUPNePA2ct5XGhYooIuKOo2Ra6Rdlw0z8XurPgXA79xjuTWPUe8D-9sZRz9ZVdQkJmMyBw60iD1099hoT7s31UmkPn-bC-Oc47MwDkwqtXIixUOTqQ)

![](https://lh4.googleusercontent.com/qVn1QZUTNtooTUxNWWqpmmPy3OmDTnpwj7lFruAZmej8iOzI0P2GjKPSDrWhmVk1X9x8wYB1eg23Nfa2iUO12uRwtHq22XojOVmr38cmIaDlvfd7HgVnr1nvFAdngSp6lOMOug-z)

In the details panel, you can configure the EQS service.

* **Query Template:** The Environment Query to use for this service (will discuss in a later section).
* **EQS Blackboard Key:** The Blackboard key which contains the Environment Query to use (alternative option to Query Template), allowing for dynamic Query selection.
* **Query Config:** Key-value store for parameters passed into the Query
* **Run Mode:** What results to use from the Query.

![](https://lh3.googleusercontent.com/yNgwx2JdK_wJA4YcVbxXN6Wz7yOipUlyfAOz1sbtX3NT0VDCy5l0NyBCvqVCrvwJPX6AOLNcAMALn43awHS7DVx4tpDO8m-BGnYXNt2VLFJll9Q92SVPuOnRiv91HM4IHHFaFtaX)

* **Single Best Item:** Uses the item with the highest score.
* **Single Random Item from best x%:** Uses a random item within the top x% items.
* **All Matching:** Uses a random item which passes filters, ignoring score.

Now, let’s view the _Query_:

![](https://lh4.googleusercontent.com/eEZmpUWoRZZgJTJgy7h9KQT2cHf_2750Gy_Us9bptqT7GwtNmZlOIJBiIQJkVMyMGWbkYEzhbNT6Af-MzmlYZvG5-uPKMlz_btOKcVqjxNmImba92Xg1jppXfkV6wADU7_2c9E1X)

The generator for this _Query_ is a Pathing Grid. You can select your own generator by dragging from the Root node:

![](https://lh5.googleusercontent.com/JctnJc8gqkO-rp66ws5jB6Q-l9m2evlaZIK4S2dVAA3FPCwB4aQduQpr0Ko_Cas6IrlRGrewwhxIlk7zKqXWGbhgbkJO_asiUa4HVg9M_YbrYMYHpLR0h7mKyQTB6dSMg53u0ZAy)

You can adjust many properties in the Pathing Grid generator:

![](https://lh5.googleusercontent.com/WzNG_aCpvJ6GUSDlQPJ67oSR0VqYv3BDBGeRjn1cBwoyEGdLNhm4X8awgdBzpO7JA7RWueOpKQSBOBO2oud6AVcysMUG25VVSwU27w-rObtPZvpQf4Ef1qnRGl2HiBO5t1v-H7wq)

* **Grid Half Size:** This is how far in each direction the pathing grid will be generated in a square around “Generate Around”.
* **Space Between:** The spacing between each point in the pathing grid. Increasing this will make the set of points more sparse, good for selecting only a few locations where it doesn’t matter to be precise (regrouping behavior, battle preparation, etc.) Making it more dense is good in small areas while in combat.
* **Generate Around:** The Environment Query Context to generate the pathing grid around.

![](https://lh6.googleusercontent.com/aKUWp1QaKeWXWCTAY9crz9vqkZ1rBhzt93mUre5DpEY5_Vfvh1H5on1PPorUIjoTS4gHs9u6oaXC8LrFDvpZeolaegLWGVkgoCgRs7QkNseH_cPSRU3wZo34YDNGNY1Oqvl4CAeX)

The Item context is an internal built-in query and should not be used. 

The built-in Querier context is the AI character performing the Query.
Lastly, we currently have one context implemented in our project: AllPlayers, which gets all players (should only be one). It is implemented in Blueprint, and you can create your own Blueprint child class of EnvQueryContext to create your own. Here is the implementation for AllPlayers:

![](https://lh6.googleusercontent.com/kmhxXjQTfMgCbtFIRsMljMQLOPhLWYGsmUtX8I3CEVXER0JNEjcg2rfYGdpKDxvYpD9strhGywbtfbqkPubaYFIKtM1ylQCnAwxJVniJFSNIVS8oPsDMO97Qgr0-0WnOECrX1l6b)

**Projection Data** provides advanced control of the navigation used for this generator.

You can create a new navigation filter, and adjust settings per navigation area. You can use navigation areas as markup, to include or exclude from the navigation filter, as well as set costs for the area:

![](https://lh4.googleusercontent.com/g7HW4VPvyrLxZy0znu62CMaUFoSL-FVtP0Kgvgt4UdzKK9nEqjwjy92QBmyJy9v5yziIEoH7jgInoNcg3LrMZTTRpSCH_VqezwwapS-9YXAwOoSbZXlA94lGWcMTyE0kAsEr58-e)

The next component is _tests_ of a generator. These score and/or filter the set of points from the generator.

![](https://lh6.googleusercontent.com/FIYGrMXDDlGlspHW1ewA4m3NE3PbwKcRxMmBV3VbRCNhiYQFKz5wC-kJgX-LiaMMKUUIyjRhuNPeE9k0S8VZmjK8Qo9CoAI31kU-bw1BET7G36kceI12B3Ffvv37y2EnMe2OHgpp)

The PathExist _test _checks if a path exists from the querier to the item (a point in the grid).

![](https://lh6.googleusercontent.com/fRCjq6pT6-g83wuL816cOotpJDFLneQ4XVLWbOp-LIfah34q5EM1H7CKgQZU5z3mQ_DkX2ODDj6USGWCsfk_xk1AqDG3PphL21eZ3l60ym_fb6A-FLrCaiULbmK0ih9eax-OoYvn)

It filters out those which do not have a valid path.

Next, let’s see this distance _test_:

![](https://lh6.googleusercontent.com/k166TemAROWYMvSjl-RDPsJYeMahyuECYJVzr-kRg8JeCwNG4AjJG1CkpbXn245BV0GZEx7MX1a5GPFOBVHOUB09XEgoTUg9i8MdCfxnRbZHQyUh30DKvd3m2u9DnINWa3VmNhpm)

![](https://lh3.googleusercontent.com/DzSjQS3558ODLFqX9EUv0a2g_iI8epzes1BKIp_4nLoJyQtP3dBTvtLU7oCTVd-zTN4q6sFU7ru-zutO_aEQqBLFea523EbhyxP1NZV14_xUqmy0qkFKKwGKvkoAqN_qzIcvI2jN)

These settings find the 3D distance (**Test Mode**) from players (**Distance To**), and only select points which are at least 2000cm away (**Float Value Min**) from the player, and at most 5000cm (**Float Value Max**) away from the player. Points which are further away are scored higher, so that the AI prefers being further away from the player when retreating.