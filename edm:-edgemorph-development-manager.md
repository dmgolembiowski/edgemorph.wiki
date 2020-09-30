# edm: edgemorph development manager
_the command line tool for the edgemorph framework_

***

## Formal specification

***

* **`edm init`** [ _directory_name_ | _._ ] 
> _Initializes an edgemorph project in the `directory_name` specified. If `directory_name` is neither empty nor the `.` character, and the directory does not already exist, then this call creates the directory. Otherwise, the current working directory is assigned by default. This value becomes the `project_root` variable. Next, the command creates the `edb_modules` folder under the `project_root`. Then, `$project_root/edb_modules/mod_${project_root}.edgeql` is created and pre-populated with:_

```sql
module ${project_root} {

}
```

> _Finally, `$project_root/edgemorph.toml` is created. It is pre-populated with:_

```toml
[edgemorph]
enable_rs_binding = "true"
enable_py_binding = "true"
project_root      = ["${project_root}"]
mod_directories   = [
    "${project_root}/edb_modules"
]
edgemorph_output  = {
    rust = [
        ["mod_${project_root}.edgeql", "${project_root}/src/lib/edm_${project_root_last_child}.rs"]
    ],
    python = [
        ["mod_${project_root}.edgeql", "${project_root}/${project_root_last_child}/edm_${project_root_last_child}.py"]
    ]
}

[edgedb]
databases         = { 
    edgedb_primary = [{
        dsn     = "", 
        modules = ["${project_root}/edb_modules/mod_${project_root}.edgeql"]
    }]
}
```

***

* **`edm add`** [ _new_module_`.edgeql` ]
> _If `new_module` is present on the filesystem and does not conflict with any module names already allocated within `edgemorph.toml`, then its information is written to `edgemorph.toml` and is registered with each of the possible database names._