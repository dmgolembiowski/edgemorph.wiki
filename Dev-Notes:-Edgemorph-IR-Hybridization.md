For the `app` module:

```sql
module app {
    abstract type Named {
        required property name -> str;
    }

    abstract type HasAddress {
        property address -> str;
    }

    type User extending Named, HasAddress {
        # define some user-specific properties and a link
        multi link friends -> User;

        # define an index for User based on name
        index on (__subject__.name);
    }
}
```

We observe the corresponding _introspection_:

```js
{
  Object {
    id: 7df4d277-3b67-11eb-a6d5-e92d78154d3f,
    name: 'app::HasAddress',
    is_abstract: true,
    kind: 'object',
    enum_values: {},
    material_id: {},
    bases: {Object {id: 7086e44d-188d-11eb-ac5e-930013d4518f}},
    ancestors: {Object {id: 7086e44d-188d-11eb-ac5e-930013d4518f}, Object {id: 70830892-188d-11eb-8e33-33c7d1a65abf}},
    union_of: {},
    intersection_of: {},
    pointers: {Object {cardinality: One, required: false, name: 'address', expr: {}, target_id: 00000000-0000-0000-0000-000000000101, kind: 'property', pointers: {}}},
    array_element_id: {},
    tuple_elements: {},
  },
  Object {
    id: 7df1ccef-3b67-11eb-bcc8-cd96a17538eb,
    name: 'app::Named',
    is_abstract: true,
    kind: 'object',
    enum_values: {},
    material_id: {},
    bases: {Object {id: 7086e44d-188d-11eb-ac5e-930013d4518f}},
    ancestors: {Object {id: 7086e44d-188d-11eb-ac5e-930013d4518f}, Object {id: 70830892-188d-11eb-8e33-33c7d1a65abf}},
    union_of: {},
    intersection_of: {},
    pointers: {Object {cardinality: One, required: true, name: 'name', expr: {}, target_id: 00000000-0000-0000-0000-000000000101, kind: 'property', pointers: {}}},
    array_element_id: {},
    tuple_elements: {},
  },
  Object {
    id: 7df70180-3b67-11eb-9b96-c3226cdb945a,
    name: 'app::User',
    is_abstract: false,
    kind: 'object',
    enum_values: {},
    material_id: {},
    bases: {Object {id: 7df1ccef-3b67-11eb-bcc8-cd96a17538eb}, Object {id: 7df4d277-3b67-11eb-a6d5-e92d78154d3f}},
    ancestors: {
      Object {id: 7df1ccef-3b67-11eb-bcc8-cd96a17538eb},
      Object {id: 7df4d277-3b67-11eb-a6d5-e92d78154d3f},
      Object {id: 7086e44d-188d-11eb-ac5e-930013d4518f},
      Object {id: 70830892-188d-11eb-8e33-33c7d1a65abf},
    },
    union_of: {},
    intersection_of: {},
    pointers: {
      Object {
        cardinality: Many,
        required: false,
        name: 'friends',
        expr: {},
        target_id: 7df70180-3b67-11eb-9b96-c3226cdb945a,
        kind: 'link',
        pointers: {
          Object {cardinality: One, required: true, name: 'source', expr: {}, target_id: 7df70180-3b67-11eb-9b96-c3226cdb945a, kind: 'property'},
          Object {cardinality: One, required: false, name: 'target', expr: {}, target_id: 7df70180-3b67-11eb-9b96-c3226cdb945a, kind: 'property'},
        },
      },
    },
    array_element_id: {},
    tuple_elements: {},
  },
}
```

and SDL document _abstract syntax tree_:

```python
Schema <0x7fb2054bbd90> (
    declarations = [
        ModuleDeclaration <0x7fb2054bbf40> (
            name         = ObjectRef <0x7fb2054bbfa0> (
                name = 'app'
            ),
            declarations = [
                CreateObjectType <0x7fb2054d7130> (
                    is_abstract = True,
                    name        = ObjectRef <0x7fb2054d7160> (
                        name = 'Named'
                    ),
                    commands    = [
                        CreateConcreteProperty <0x7fb2054d72b0> (
                            is_required = True,
                            target      = TypeName <0x7fb2054d72e0> (
                                maintype = ObjectRef <0x7fb2054d7310> (
                                    name = 'str'
                                )
                            ),
                            name        = ObjectRef <0x7fb2054d7550> (
                                name = 'name'
                            )
                        )
                    ]
                ),
                CreateObjectType <0x7fb2054d7880> (
                    is_abstract = True,
                    name        = ObjectRef <0x7fb2054d78b0> (
                        name = 'HasAddress'
                    ),
                    commands    = [
                        CreateConcreteProperty <0x7fb2054d7a00> (
                            target = TypeName <0x7fb2054d7a30> (
                                maintype = ObjectRef <0x7fb2054d7a60> (
                                    name = 'str'
                                )
                            ),
                            name   = ObjectRef <0x7fb2054d7ca0> (
                                name = 'address'
                            )
                        )
                    ]
                ),
                CreateObjectType <0x7fb2054d7fd0> (
                    name     = ObjectRef <0x7fb2054de040> (
                        name = 'User'
                    ),
                    commands = [
                        CreateConcreteLink <0x7fb2054de190> (
                            target      = TypeName <0x7fb2054de1c0> (
                                maintype = ObjectRef <0x7fb2054de1f0> (
                                    name = 'User'
                                )
                            ),
                            cardinality = <SchemaCardinality.Many: 'Many'>,
                            name        = ObjectRef <0x7fb2054de430> (
                                name = 'friends'
                            )
                        ),
                        CreateIndex <0x7fb2054de670> (
                            expr = Path <0x7fb2054de6a0> (
                                steps = [
                                    Subject <0x7fb2054de6d0> (),
                                    Ptr <0x7fb2054de820> (
                                        ptr       = ObjectRef <0x7fb2054de850> (
                                            name = 'name'
                                        ),
                                        direction = <PointerDirection.Outbound: '>'>
                                    )
                                ]
                            ),
                            name = ObjectRef <0x7fb2023976a0> (
                                name = 'idx'
                            )
                        )
                    ],
                    bases    = [
                        TypeName <0x7fb202397d30> (
                            maintype = ObjectRef <0x7fb202397d60> (
                                name = 'Named'
                            )
                        ),
                        TypeName <0x7fb202397fa0> (
                            maintype = ObjectRef <0x7fb202397fd0> (
                                name = 'HasAddress'
                            )
                        )
                    ]
                )
            ]
        )
    ]
)
```

Ideally, the compiler wants to squish both shapes into a single [monomorphism](https://mrale.ph/blog/2015/01/11/whats-up-with-monomorphism.html) for generating code structures. The idea is that we want to `match` linear combinations of properties onto a new dynamic type with the methods and features that we think it should have.   

Querying with introspection is going to provide like ~80% (or more) of the baseline stuff we need. However, my current usage doesn't give a complete picture. It's currently missing relevant details that we gather from AST, like how `index on (__subject__.name)` creates an index via the outbound pointer direction. EdgeDB (internally) knows this, but our clients will not if we exclusively rely on introspection.

This may seem trivial, but it matters to me because I want Edgemorph to be the Rosetta stone between EdgeQL and every other programming language. We can't lose entire statements like `index on` if we want clients to be able to modify the autogenerated source files, and reflect those changes on the EdgeDB modules. It makes me seriously wonder if I should be prioritize [Haxe](https://github.com/HaxeFoundation/haxe) bindings as the first non-Rust/non-Python language.