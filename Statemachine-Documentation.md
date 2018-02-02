### Package `stateMachine` contains: 
* The implementation of the desired state machine, which should encapsulate the application-logic.
* The abstract class AbstractState, which defines the methods and attributes of a generic state.
* The derived concrete states, which correspond to the application logic. In case of MMA the application logic contains three states (these are encapsulated in the classes StateUnknown, StateDriving, StateWalking).
* The callback-interface IParentStateMachine. This allows the concrete states to inform the state machine, if the state has changed.
* The state machine, which is represented by the class StateMachine.
* The interface IStateMachine, which encapsulates the complete package statemachine from other components and packages of the SSF.