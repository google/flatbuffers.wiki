This is a long topic, but one thing to highlight is the _range_ of possible use cases you address with the whole FlatBuffers eco-system:

```
<-- speed(C++) -------------------------- flexibity -->
   -flatb-structs-
              ------flatbuffer-tables------
                                       -flexbuffers-
-structs-
           -capnproto-
                             ---protobuf---
                                        -----json------
```

Meaning even if you don't need to be particularly fast or flexible with your current use-case, FlatBuffers scales in every direction, with more representation choices than any other serialization system.