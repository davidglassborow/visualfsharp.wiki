2900 in ilwrite.fs, newGUID
3020 in ilwrite.fs, pdbData

timestamp is `(System.DateTime.UtcNow - DateTime1970Jan01).TotalSeconds |> int`
line 2818

`mono fsc.exe test.fs; cp -f test.exe test2.exe;  mono fsc.exe test.fs; cmp -l test.exe test2.exe`

- [ ] Add as +/- to CompileOps.fsi
- [ ] Throw error is Version set to * (None ?), add error resource
- [x] Add deterministic option to WriteILBinary options
- [ ] Confirm what C# does
- [ ] Confirm what timestamp should do if deterministic ? Year of FSharp start ? do we use more hash bits in the MVID
- [ ] Add tests (to prove deterministic, but any code change makes in undeterministic too)

In csc, under " - CODE GENERATION - "

    
    /deterministic                Produce a deterministic assembly
                                  (including module version GUID and timestamp)
    
- [update the spec to do what C# is doing](https://github.com/dotnet/coreclr/issues/1615)
- [roslyn uber issue](https://github.com/dotnet/roslyn/issues/372)
- [roslyn deterministic mvid+guid](https://github.com/dotnet/roslyn/issues/926)

From http://blog.paranoidcoding.com/2016/04/05/deterministic-builds-in-roslyn.html

To create the MVID and time stamp with repeatable unique values the compiler uses cryptographic hashes. It takes the content of the PE with the above entries set to 0 and runs it through a SHA1 3 hash. The resulting 20 bytes are then carved up into a GUID (16 bytes) and a time stamp entry (4 bytes, high bit always set). A similar operation is performed for the PDB ID. This means the above values will be repeatable and unique for a given set of inputs.

The combination of the explicit ordering guarantee and the predictable values for MVID, PDB ID and timestamp allow us to produce fully deterministic PE outputs from the compiler. They will be identical byte for byte.


- [update the spec to do what C# is doing](https://github.com/dotnet/coreclr/issues/1615)
- [roslyn uber issue](https://github.com/dotnet/roslyn/issues/372)
- [roslyn deterministic mvid+guid](https://github.com/dotnet/roslyn/issues/926)

From http://blog.paranoidcoding.com/2016/04/05/deterministic-builds-in-roslyn.html

To create the MVID and time stamp with repeatable unique values the compiler uses cryptographic hashes. It takes the content of the PE with the above entries set to 0 and runs it through a SHA1 3 hash. The resulting 20 bytes are then carved up into a GUID (16 bytes) and a time stamp entry (4 bytes, high bit always set). A similar operation is performed for the PDB ID. This means the above values will be repeatable and unique for a given set of inputs.

The combination of the explicit ordering guarantee and the predictable values for MVID, PDB ID and timestamp allow us to produce fully deterministic PE outputs from the compiler. They will be identical byte for byte.