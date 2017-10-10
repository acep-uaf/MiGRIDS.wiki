For inherited tags that have not been modified please see the [`componentDispatchControlDescriptorInterface`](https://github.com/mmuellerstoffels/GBSTools/wiki/componentDispatchControlDescriptorInterface) documentation. 

If a tag is inherited, but has been modified or limited in its use it is denoted with an * in the title.

### `childOf` tag*
The `childOf` tag names the direct parent. For the `generalParameterDispatchControlDescriptor` implementation this is `componentDispatchControlDescriptorInterface`implementation.

### `prevLoadTime` tag
The `prevLoadTime` tag describes how far back the is used to assess previous load levels in order to predict future load levels. The assessment method is defined by parameter `prevLoadAss`. 

***Attributes:***

`value`: Default is 5 min. 

`unit`: Minutes. 

### `prevLoadAss` tag
The `prevLoadAss` tag is the method used to assess the previous load in order to predict what the future load will be. 'value' is a string. Options include 'average', 'weightedAverage' and 'trend' . Default is 'average'. This is just the average of the previous period described by 'prevLoadTime'.

***Attributes:***

`value`: Default is 'average'. 

`unit`: NONE. 

