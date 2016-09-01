### Download and install additional resources

1) Specify the resource, e.g.
```rb
resource "kmarkus_rFSM" do
      url "https://github.com/kmarkus/rFSM.git", :branch => "master"
end
```

2) use the resource

```rb
resource("kmarkus_rFSM").stage{

    #this is because the path is more complicated then standard prefixes
    bindingsShare = Pathname.new("#{share}/yarp/bindings")
    bindingsShare.install Dir["*"] #e.g. copy all files
}
```