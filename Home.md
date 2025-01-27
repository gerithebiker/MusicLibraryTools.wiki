# Welcome to the MusicTools wiki!

The goal of this minimalist music library handling tool set is to be able to easily manage your music collection. I like to use a Commander-like tool to manage files, not Explorer or Finder, those guyz are very uncomfortable for me. These script were designed to use primarily with a commander, though you can use them individually in command line. Not too recommended though, as the parameter handling can be a bit overwhelming... The music library should strictly follow this file structure:

     LibraryRoot ┐
                 ├ MyBand ┐
                 │        ├ 1999 - MyBand's First Album (2001 Blue Note 16-44)
                 │        ├ 2000 - MyBand's Awesome Album (2005 Atlantic 16-44)
                 │        ├ 2001 - This is Live! (2015 Sony DSD64)
                 │
                 ├ One Of My Favorite ┐
                 │                    ├ 2011 - This Was A Great Year (Warner DSD128)
                 │                    ├ 2012 - with Jack, What a Good Music (24-96)

And so on. This is easy with the genres like jazz, pop, rock, but a bit more tricky with classical music. It is because it is still very important the album was issued under who's name, like the conductor, or the first violinist, but the composer is still important. How I think could work is to keep the "pop" structure, but create pointer under the composer's name, so you can find the music coming from another direction. The folder structure for classical music should look like this:

            ├ Little Man {classical, piano} ┐
            │                               ├ 2001 - Beethoven Piano Works CD1 (2015 Sony DSD64)
            │                               ├ 2001 - Beethoven Piano Works CD2 (2015 Sony DSD64)

And the pointer structure for Beethoven:

            │
            ├ Beethoven {classical, composer ┐
            │                                ├ Little Man {piano}, 2001 - Beethoven Piano Works CD1 (2015 Sony DSD64) -> ..\..\Little Man {classical, piano}\2001 - Beethoven Piano Works CD1 (2015 Sony DSD64)
            │                                ├ Little Man {piano}, 2001 - Beethoven Piano Works CD2 (2015 Sony DSD64) -> ..\..\Little Man {classical, piano}\2001 - Beethoven Piano Works CD2 (2015 Sony DSD64)

As you can see the pointers are using relative addressing. This is because if for some reason you need to migrate to a different drive/folder, then it can be done seamlessly. Or if you just want to mount the library into a different path, you don't need to worry about the links. To keep this folder structure would be nightmare if one had to do manually. This tool-set will help you to keep the structure, create the pointers easily, and even migrate the library to a network drive.
