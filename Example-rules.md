**Description:** Trashing files from a defined folder based on the file-extensions.

The following rule will delete all *.iso files from  ~/Downloads/

```ruby
rule 'Trash: ISOs from Download folder' do
    trash(dir('~/Downloads/*.iso'))
end
```

***
**Description:** Moving files based on last access date to another location

The following rule will move all files matching the name pattern from ~/Desktop/ to ~/Documents/Misc Screenshots/ if they haven't been accessed for 1 week.
```ruby
rule 'Misc Screenshots' do
    dir('~/Desktop/Screen shot *').each do |path|
      if 1.week.since?(accessed_at(path))
        move(path, '~/Documents/Misc Screenshots/')
      end
    end
end
```

***

