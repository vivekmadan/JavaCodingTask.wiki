## Add PriorityList service
Add passengers to priority list
```mermaid
 graph LR;
      A[AddPriorityList]-->C[Sabre];
      C-->D[SWS-CKIPassengerDetails];
      C-->E[SWS-addToPriorityList];
      AA[Loyalty upgrades]-->A;
      BB[Mobile App]-->A;
style A fill:#FFF933
```