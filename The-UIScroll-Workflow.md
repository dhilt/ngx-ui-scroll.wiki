**This doc is outdated**. This is for ngx-ui-scroll v1.11.1 and lower. Since ngx-ui-scroll v2.0.0 (March, 2021) the Workflow lives inside vscroll project and the actual information regarding the Workflow can be taken from the **[vscroll Workflow wiki page](https://github.com/dhilt/vscroll/wiki/VScroll-Workflow)**.

________

The UIScroll Workflow is the main part of the logic across the ngx-ui-scroll library. It defines the sequences of the processes that the Scroller super-entity goes through. It's a kind of state machine, where each process could be treated as separate state. The logic of this state machine is implemented completely separate from the other layers/entities: [src/component/workflow-transducer.ts](https://github.com/dhilt/ngx-ui-scroll/blob/master/src/component/workflow-transducer.ts).

The following diagram should help to understand the implementation of the UIScroll Workflow transducer.

![ngx-ui-scroll Workflow v7.1](https://user-images.githubusercontent.com/4365660/78610035-b06dac00-786c-11ea-9eb4-46f9c33e5152.png)

The Inner Loop details are presented separately:

![ngx-ui-scroll Workflow v7.3 Inner Loop](https://user-images.githubusercontent.com/4365660/102426090-b634a780-401f-11eb-9b4f-1e5d2a767e81.png)
