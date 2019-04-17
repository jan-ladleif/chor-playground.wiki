This page gives an overview of the relevant metamodel elements for BPMN choreography diagrams.

- [`Definitions`](#-definitions-)
- [`Gateway`](#-gateway-)
- [`Event`](#-event-)
- [`EventDefinition`](#-eventdefinition-)
- [`ChoreographyActivity`](#-choreographyactivity-)
  * [`ChoreographyTask`](#-choreographytask-)
  * [`SubChoreography`](#-subchoreography-)
  * [`CallChoreography`](#-callchoreography-)
- [`Participant`](#-participant-)
- [`Message`](#-message-)
- [`MessageFlow`](#-messageflow-)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

---

### `Definitions`

- `Definitions` is the top-level element of every choreography model.
- It contains a set of `RootElements`, which in particular includes
  - `Choreography`,
  - `Message`,
  - `ItemDefinition` and
  - `EventDefinition`.
- There can be multiple `Choreography` instances which may be linked using `CallChoreography`.
- They share the item and event definitions to be able to correlate them between different choreographies.

![image](https://user-images.githubusercontent.com/17142708/56284344-83ccfb80-6114-11e9-8e73-a41ff4527218.png)

### `Gateway`
A `Gateway` is used to split or merge sequence flow.

![image](https://user-images.githubusercontent.com/17142708/56144231-52342300-5fa2-11e9-97e0-5e8cc63b1686.png)

- Contained in `FlowElementsContainer` (=> `Choreography`, `SubChoreography`).
- We consider three types of gateways:
  - `ExclusiveGateway`, sometimes called data-based exclusive gateway, which splits the flow according to formal conditions.
  - `ParallelGateway`, which splits the flow into parallel sequences.
  - `EventBasedGateway`, which splits the flow based on the occurence of events.

![image](https://user-images.githubusercontent.com/17142708/56144362-890a3900-5fa2-11e9-88a7-a2f1360fad41.png)

### `Event`
An event is an element that throws or catches triggers according to its `EventDefinition`.

![image](https://user-images.githubusercontent.com/17142708/56145357-7264e180-5fa4-11e9-8539-e5a206bc88f2.png)

### `EventDefinition`
The `EventDefinition` specifies the concrete trigger type of an event.

- Contained in `Definitions`.
- __An `Event` in our case has exactly one `EventDefinition`.__
- We do not care about the content of the `EventDefinition`.
- However, for a catching event to match with a throwing event they need to reference the exact same `EventDefinition`.

![image](https://user-images.githubusercontent.com/17142708/56188051-bac3e400-6024-11e9-949f-1266d1d1ef80.png)

### `ChoreographyActivity`

- `ChoreographyActivity` is the common superclass of choreography tasks, sub-choreographies and call choreographies.
- It references at least two `Participants` and one `initiatingParticipantRef`.

![image](https://user-images.githubusercontent.com/17142708/56285333-428a1b00-6117-11e9-99ba-3e1e3e4bddc0.png)

#### `ChoreographyTask`
- A `ChoreographyTask` must reference **exactly 2** `Participants`.
- It must reference at least one `MessageFlow` from the initiating to the other participant, and may reference a second response message flow in the other direction.

#### `SubChoreography`
- A `SubChoreography` may reference more than 2 `Participants`.
- It is a `FlowElementsContainer` and thus contains additional `FlowElements`.
- The contained `FlowElements` use the same `Participants`, `MessageFlows`, etc.

#### `CallChoreography`
- A `CallChoreography` may reference more than 2 `Participants`.
- It references another `Choreography` with its own `Participants`, `MessageFlows`, etc.
- `ParticipantAssociations` must be used to map each participant of the called choreography with one from the list of `participantRefs`.

### `Participant`
![image](https://user-images.githubusercontent.com/17142708/56285006-70bb2b00-6116-11e9-98d8-c7feec98b008.png)

- Roles in the choreography are defined using `Participants` contained in `Collaboration` (=> `Choreography`).
- Mappings between participants of different choreographies may be added with `ParticipantAssociation`.

![image](https://user-images.githubusercontent.com/17142708/56285072-9a745200-6116-11e9-838a-22c1e4554101.png)

### `Message`
`Message` specifies the content of the messages exchange between sender and receiver of a task.

![image](https://user-images.githubusercontent.com/17142708/56096030-18501780-5ee3-11e9-91fb-a89e59018835.png)

- Contained in `Definitions` as a `RootElement` (in `rootElements`).
- Has a `name` that is displayed alongside the message icon.
- Has an `itemRef` that links to an `ItemDefinition`, which contains the structure of the message in `structureRef`.
- `structureRef` can be anything, probably a `String` containing some kind of schema.

![image](https://user-images.githubusercontent.com/17142708/56096018-e6d74c00-5ee2-11e9-9f84-698ac2af4570.png)

### `MessageFlow`
`MessageFlow` connects choreography `ChoreographyTask` with `Message`.

![image](https://user-images.githubusercontent.com/17142708/56095684-94486080-5edf-11e9-8ccf-0dace1804b0a.png)

- Contained in `Collaboration` (=> `Choreography`).
- There must be at least one `MessageFlow` for each `ChoreographyTask`.
- __We guarantee that there is a `Message` attached to the flow.__
- `name` does not really serve a purpose.
- `sourceRef` and `targetRef` must both be contained in the task's `participantRefs`.
- The `MessageFlow` is the initiating one iff `sourceRef = initiatingParticipantRef`.

![image](https://user-images.githubusercontent.com/17142708/56095885-898ecb00-5ee1-11e9-8a2b-24ad78d86025.png)