Most types in the `xlang::meta::reader` namespace are just pointers to blobs of data in a Windows Metadata file and therefore does not provide much useful info when viewed inside of a debugger. For example, here is the default experience when trying to inspect an `xlang::meta::reader::TypeDef` object in WinDBG:

    0:000> dx value
    value                 [Type: xlang::meta::reader::TypeDef]
        [+0x000] m_table          : 0x21b59d152d8 [Type: xlang::meta::reader::table_base *]
        [+0x008] m_index          : 0x15ec [Type: unsigned int]

This is not very convenient. For example, to get the type name that this `TypeDef` refers to, you'd have to execute something like:

    0:000> dx (char*)(value.m_table->m_database->m_strings.m_first + *(int*)(value.m_table->m_data + (value.m_index * value.m_table->m_row_size) + 4))
    (char*)(value.m_table->m_database->m_strings.m_first + *(int*)(value.m_table->m_data + (value.m_index * value.m_table->m_row_size) + 4))                 : 0x21b5a3973f5 : "ISystemMediaTransportControlsButtonPressedEventArgs" [Type: char *]

This is obviously a less than ideal experience. For a better experience, you can use the `mdExts.js` debugger script to provide visualizations for a large number of types in the `xlang::meta::reader` namespace. To use the script, all you need to do is load the script in WinDBG:

    .scriptload <path to root of xlang clone>\src\scripts\mdExts.js

After that, the debugging experience should be much improved. For example, running the same command as before gives:

    0:000> dx value
    value                 : Windows.Media.ISystemMediaTransportControlsButtonPressedEventArgs [Type: xlang::meta::reader::TypeDef]
        [<Raw View>]     [Type: xlang::meta::reader::TypeDef]
        TypeName         : ISystemMediaTransportControlsButtonPressedEventArgs
        TypeNamespace    : Windows.Media
        Flags            : NotPublic | AutoLayout | Interface | AnsiClass | Abstract | WindowsRuntime
        FieldList        : [object Object]
        MethodList       : [object Object]
        InterfaceImpl    : [object Object]
        GenericParam     : [object Object]
        MethodImplList   : [object Object]
        CustomAttribute  : [object Object]
        TableName        : TypeDef

You can then use the DML "links" to view additional information about the type. For example, clicking on `CustomAttribute` gives:

    0:000> dx -r1 (*((abi!xlang::meta::reader::TypeDef *)0x21b5aee05f8)).CustomAttribute
    (*((abi!xlang::meta::reader::TypeDef *)0x21b5aee05f8)).CustomAttribute                 : [object Object]
        Size             : 0x3
        [0x0]            : Windows.Foundation.Metadata.GuidAttribute::.ctor(3086250262, 42351, 19912, 158, 17, 146, 3, 31, 74, 135, 194)
        [0x1]            : Windows.Foundation.Metadata.ContractVersionAttribute::.ctor(System.Type(Windows.Foundation.UniversalApiContract), 65536)
        [0x2]            : Windows.Foundation.Metadata.ExclusiveToAttribute::.ctor(System.Type(Windows.Media.SystemMediaTransportControlsButtonPressedEventArgs))

Unfortunately, this script will only work with WinDBG as the contents of the script are very specific to the WinDBG debugger model.