[[images/shardmap.hashing.png]]

A 64 bit hash code is computed per name, then divided up into three parts as shown in the diagram. Each part of the hash addresses a different level of the Shardmap index hierarchy: high bits address the top level shard array, giving a pointer to a shard; middle bits address a hash bucket within that shard; low bits are used to resolve collisions within the hash bucket (and collisions still may occur even when the low bits are considered, forcing a record block access and full string compare.)
