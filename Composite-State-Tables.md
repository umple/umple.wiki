# What Is a Composite State Table?
A composite state table is a state table that supports concurrent state machines. While regular state tables have rows for each state, composite state tables have rows for each state combination.
# Composite State Table Process
At a high level, the composite state table generation works like this:
* Traverse through the StateMachine and record every possible state combination and record every possible Transition.
* Create table headers for every Transition Event.
* For every state combination, create a row in the table.
* For each cell in each row, cycle through the list of state combinations and, if a state combination which the corresponding transition would lead to exists, add that state combination to the cell.
* Create table headers for every state combination.
* For every state combination, create a row in the table.
* For each cell in each row, cycle through the list of Transitions and, if a Transition is found that would lead to the corresponding state combination, add that transition to the cell.
# CompositeStateWrapper
A CompositeStateWrapper (CSW) stores a combination of states. When traversing through the StateMachine, the StateTable creates CSWs that represent every nominally possible State combination. It should be noted that the generation of CSWs does not account for unreachable State combinations, so it is possible for the StateTable to have state combinations that are actually unreachable. For example, a state combination that requires an action to occur during a state that has an automatic transition to a different state.

CSWs store states in a HashMap with the state names as keys. Since states can have nested states concurrent states, they also store a HashMap of CSWs with the parent state name as keys.
## containsState()
Takes a given state name and returns true if said state exists within the CSW or its children.
## isTransition()
See Transition Validation Function.
## checkEquality()
Checks to see if the CSW matches the given CSW state for state.
## addState()
Adds a state to the CSW.
## addChildState()
Adds child CSW under given parent state.
## addRecursiveChildState()
Given a parent state name and state, adds state as child state to parent state.
# Transition Validation Function
The CompositeStateWrapper (CSW) has a function called isTransition() which takes a Transition and another  CSW and checks whether or not the given transition would lead to the given CSW. This method is central to the building of the composite state table.

Currently, the function tries to do this algorithmically but its capabilities are limited. For example, the validation function cannot handle transitions between states that are supposed to be concurrent.

The validation function currently works off the following rules:
* fromCSW must contain from state and nextCSW must contain next state somewhere in their CSW tree.
* All states in nextCSW must contain states from fromCSW unless the state missing is the fromState.
* For each child CSW in both from and next CSWs, if fromChildCsw contains fromState and nextChildCsw contains nextState, run the validation off the child CSWs. If neither contains their respective state, check that both child CSWs are representing the same state combination.
# CompositeTransitionWrapper
A CompositeTransitionWrapper (CTW) stores a list of transitions that contain the same event but different from states and next states. When the CompositeStateWrapper (CSW) objects are being built, the StateTable (ST) extracts all Transitions found within traversed State objects and puts them into a corresponding CTW. This is done because, while each transition has a unique from state and next state combination, they can share the same event.

CTW contains the name of the transitions (event name), a list of transitions that share the same event name, and a boolean indicating whether or not at least one transition in the transition list is a guard transition.
# Composite State-Event Table
The basic logic behind creating State-Event rows is that, for each CSW row, for each event column, get all transitions corresponding to that event, then cycle through said transitions and CSWs until a combination valid transition is found and add the valid CSW to the cell. This process is complicated by two transition types: auto transitions and timer transitions. 

Auto transitions, despite each getting their own unique event key, are supposed to be represented as one single “(auto)” event. When creating the headers for the State-Event table, the “(auto)” header is only created once. All auto transitions have their event names logged in an autoTransitionNameList. When going through cycling through the eventList, if an auto transition is detected, the algorithm will get a list of every auto Transition and try to find a valid CSW transition combo. Because there’s only supposed to be one “(auto)” column, this process is only done once and all subsequent auto events are ignored.

The timer transitions do the same thing except that a column is created for each unique time. So if 2 separate transitions have a 1 second timer, there will be a single “timer(1)” column but, if 1 transition has a 1 second timer and another transition has a 2 second timer, there will be a “timer(1)” column and a “timer(2)” column.

The information required for these operations is why stateEventTableRowHtml() method in the CompositeStateTableRow class has so many arguments. 

Currently, guard transitions are not supported for the composite state-event table.
# Composite State-State Table
The basic logic behind creating State-State rows is that, for each CSW row, for each CSW column, cycle throw all transitions until a transition between the two CSWs is found, then add that transition’s event name to the cell. This process is much easier than the State-Event table because the program only needs to format the event name based on what kind of event it is. The only slightly complicated thing is with guard transitions. 

As a rule, transitions are only supposed to appear once in each state-state row. This is for 2 reasons. First, a state combination can only turn into one other state combination when given a transition. Second, when entering a state with nested states, the state the nested state will be in is always the initial state unless otherwise specified. Because of the way the CSW list is built, the earlier a CSW appears in the list, the closer to the initial state it is. Consequently, CSW that would result from a transition occurring should always the first one the validation function considers valid in the list.

Guard transitions are the exception to this rule due to the fact that they have the same event name but function as separate transitions. The “transition has occurred” rule is ignored when the transition in question is a guard transition.
# CompositeStateWrapper Generation
## buildRecursiveCompositeArray()
BuildRecursiveCompositeArray is method that recursively traverses the StateMachine’s tree structure with an ArrayList of CSWs, creating new CSWs for each state combination it finds. For each state in a given state machine, the method creates a new CSW for that state. If the StateMachine has a parent State, the cswList should already have CSWs with that parent State. The method removes said CSWs and replaces each with a copy for each State in the StateMachine. So if you have 2 CSWs already in the list with the parent State and 3 States in the StateMachine, 6 new CSWs are created.

The method creates an ArrayList of CSWs called tempCswList. The algorithm transfers the contents of the given cswList to the tempCswList and then empties the cswList. This is done because some of the CSWs might be deleted and replaced with copies.

If the tempCswList is empty, it means that no CSWs have been created yet and the States can be added to the cswList as new CSWs. This was done to fix a bug created from having no CSWs in the cswList. Otherwise, the algorithm will cycle through the tempCswList and do one of three things for each CSW.

First, if there is no parent state provided, the algorithm will cycle through all the SM’s states and create new CSWs for each state and add them to the cswList.

Second, if the CSW contains the given parent State, the algorithm will cycle through all the SM’s states and create deep copies of the CSW. It then uses the addRecursiveChildState() method to add the state to the CSW copy. CSWs are a type of tree structure so the state will appear under the parent State in said CSW copy. It then adds the new CSW back to the cswList. This results in new CSWs being created for each state under the parent State.

Third, if neither of the previous two cases are fulfilled, the CSW is added back to the cswList unchanged.
# Possible Future Developments
## Cross Concurrent Transitions
Consider the following state machine.

class Student
{
  status {
    
    CrossingGuard {
      power -> Off;
      
      Walk {
        push -> DontWalk;
      }
      DontWalk {
        push -> DontWalk;
      }
      ||
      Green {
        carApproach -> Red;
      }
      Red {
        carApproach -> Green;
        crossOver -> DontWalk;
      }
    }
    Off {
      power -> CrossingGuard;
    }
  } 
}


The event “crossOver” goes from one concurrent state to another. Currently, this is not supported by the validation function.
## CSW to Status & Vice Versa
One possible option in the future to ensure that the validation function works every time without having to do so algorithmically would be to find a way to convert a CSW into an equivalent program status with the same states and vice versa. If one could do so, the validation could be done by converting the from-CSW into a program state, applying the given Transition, converting the resultant status back into a CSW, then comparing the new CSW against the next-CSW.
The method getStatusFullName() returns a String in the information necessary to construct an equivalent CSW.
# Oddities
## Simultaneous Auto Transitions and Unreachable Concurrent States
Consider the following state event table and composite state even table.

![image](https://user-images.githubusercontent.com/28057051/165083981-d1fd3415-bba8-4145-a67a-72c50bfe9b06.png)


According to tracing tests in UmpleOnline, the correct state after “OverState (Yes || On)” is supposed to be “OverState(No || Off)”. That is to say, both the auto transition from yes to no and on to off are supposed to happen at the same time. That’s currently not the case in the composite state-event table which instead points to “OverState (Yes || Off)”.


