`ParaView` can be used to visualize our vortex simulations after running them. It’s a great way to watch how `vortex` is handling specific simulation cases. Follow these steps to download and watch your simulations on `ParaView`.

### Downloading `ParaView`

- [ ] Follow [this link](https://www.paraview.org/download/) to download `ParaView`. 
- [ ] Click on the correct version depending on your computer and download.
- [ ] If you're on a mac and you get a warning about your computer not being able to open `ParaView`, run this command to bypass: `xattr -rd com.apple.quarantine /path/to/ParaView-6.0.0.app` (or whatever version of `ParaView` you have).
### Viewing Simulations on `ParaView`

- [ ] Once you open it up, you should come to a screen like this: 
<img width="500" height="300" alt="Screenshot 2025-08-12 at 4 02 40 PM" src="https://github.com/user-attachments/assets/4deea830-b7ee-487f-84c3-01d4be21e4d8" />


- [ ] Normally our visualizing in `ParaView` happens after you've run your `vortex` simulation, so make sure you've done that before trying to visualize data.
- [ ] After you've run the simulation, you're going to navigate to the output file directory (whatever folder you put in after `--output` when you ran). By first clicking on this icon in the top left corner:
<img width="43" height="36" alt="Screenshot 2025-08-12 at 3 16 15 PM" src="https://github.com/user-attachments/assets/1bd85d90-a0f0-4d70-85ef-ace0f67ce7be" />

- [ ] Next, navigate to your output folder. You should see a group of `particles..vtk` files. You can think of each of these files as a frame of your simulation. If you set your `--save_every` to 24, then there will be 1 `.vtk` per every day of simulation time, if you set your `--save_every` to 1, then there will be 1 `.vtk` file per every hour. 
- [ ] Left-click on the `particles..vtk` group and hit `OK`. Make sure you click on the `Group` option and not individual files. 
- [ ] You should now see that group in your Pipeline Browser like this:
<img width="366" height="125" alt="Screenshot 2025-08-12 at 3 27 03 PM" src="https://github.com/user-attachments/assets/c09e38d2-72bb-4a71-999f-2336c749e47c" />

- [ ] These bars will probably say Solid Color and Surface, like this:
<img width="468" height="49" alt="Screenshot 2025-08-12 at 3 27 41 PM" src="https://github.com/user-attachments/assets/03503db1-119f-4c09-8166-0890a36027a7" />

- [ ] Change these to Height (or Relative or Potential Vorticity, depending on what you want to see) and Point Gaussian.
- [ ] You should now see the first frame of your simulation! This is what it looks like for the `Galewsky` simulation.
<img width="700" height="480" alt="Screenshot 2025-08-13 at 8 53 40 AM" src="https://github.com/user-attachments/assets/a879a1d6-bacd-4ccc-9ff4-9f83ca9da3b5" />


- [ ] Press the green play button at the top to watch and enjoy your simulation.
### Using `ParaView`
- [ ] If you want to view your simulation before it's finished running, you can do that too. To refresh and see the new files, right click on your particles.vtk Group in the Pipeline Browser and hit `Reload Files`. You should see the max amount of files go up, and you can watch the new frames in the simulation. You can also rename your `.vtk` group in that dropdown menu.
- [ ] If you want to reset your scale, hit this button: (Note that your scale may differ in different frames of the simulation, so be cognizant of where you set the values).
<img width="45" height="35" alt="Screenshot 2025-08-12 at 3 35 12 PM" src="https://github.com/user-attachments/assets/7c237a5b-4911-4cd4-bf85-0c1adb14ced2" />

- [ ] You can toggle between multiple simulations in `ParaView`. To do this, repeat the same process for loading in the `.vtk` file group. Note that for each simulation you must store your outputs files in different directories if you want to keep both outputs, or else old output files will be erased and replaced with new ones. 
- [ ] Toggle the eye icon next to `.vtk` groups in order to switch between seeing different loaded simulations:
<img width="40" height="22" alt="Screenshot 2025-08-12 at 3 40 17 PM" src="https://github.com/user-attachments/assets/4889d0bc-2af1-465d-a8ee-284e12c1fe20" />

- [ ] You can also change stylistic preferences by adjusting opacity and other such options in the Properties menu.
- [ ] If you have multiple simulations open, it might be helpful to right click on each `.vtk` group that you are not using and hit Ignore Time. This makes it so that `ParaView` will have the correct amount of frames for the simulation you're working on.
- [ ] You can construct a histogram bar chart of values from your simulation by pressing this:
<img width="42" height="35" alt="Screenshot 2025-08-12 at 3 45 25 PM" src="https://github.com/user-attachments/assets/9977d26c-b28c-448d-814e-177df43ac8b5" />

- [ ] In order to view your simulation using `Delaunay triangulation`, navigate using the top bar to Filters/Alphabetical/Delaunay 2D. You'll notice that you can now view the simulation using the `Surface` setting. 
     - [ ] In order to view each individual triangle, in the Properties tab change `Surface` to `Surface with Edges` and scroll in.