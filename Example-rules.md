**Description:** Trashing files from a defined folder based on the file-extensions.

The following rule will delete all *.iso files from  ~/Downloads/

```ruby
rule 'Trash: ISOs from Download folder' do
    trash(dir('~/Downloads/*.iso'))
end
```

***

