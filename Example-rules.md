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
rule 'Move: Screenshots based on atime' do
    dir('~/Desktop/Screen shot *').each do |path|
      if 1.week.since?(accessed_at(path))
        move(path, '~/Documents/Misc Screenshots/')
      end
    end
end
```

***
**Description:** Adding files to iTunes on Mac OS X

The following rule will move all mp3 files from ~/Downloads/ to ~/Music/iTunes/iTunes Media/Automatically Add to iTunes/. As a result they should be added to your iTunes Library.

```ruby
# NOTE: Currently, only Mac OS X supports `duration_s`.
rule 'Mac Only: Add to itunes' do
    dir('~/Downloads/*.mp3').each do |path|
      if duration_s(path) > 30.0
        move(path, '~/Music/iTunes/iTunes Media/Automatically Add to iTunes/')
      end
    end
end
```

