**Configuring PAT**
1. Define inside and outside interfaces (See 6-1)
2. Create an Access Pool " ip nat pool (pool name) _ip of pool_ netmask _mask_
3. Create and Access list " access-list 1 permit _ip_ _wildcard mask_
4. Assign pool and access rule to an interface "ip nat inside source list _list number_ _pool name_ overload