# Lottie Vectors Program Options

***


You can supply Lottie Vectors with a configuration file "lvectors.dat" or you can set one of the Following workspace variables.

Most of these do not affect the position map, the display options may need to be changed depending on your computer platform and sometimes for the data set. The values shown are the defaults.



<B>rotation</B> -also impacts the position map table<BR>
rotate=0;<BR>
rotation_origin_x=0;<BR>
rotation_origin_y=0;<BR>


<B>position map output</B><BR>
position_map_origin_x=0;<BR>
position_map_origin_y=0;<BR>
position_map_scalar=1;<BR>


<B>force vectors</B><BR>
force_map_scalar=1;<BR>
force_vector_scalar=1;<BR>


<B>::dataset processing::</B> for exteme single-point high/low peaks<BR>
manual spike cutting<BR>
force_data_spike_cut_value_high=0;<BR>
force_data_spike_cut_value_low=0;<BR>
force_data_spike_trim_peaks_value=0;<BR>
automatic (manual first processes then auto)<BR>
force_data_spike_cut_auto=false;<BR>

0 to 10 more spikes are cut<BR>
0 to -10 less spikes are cut<BR>
force_data_spike_cut_auto_value=0;<BR>

<B>display</B><BR>
display_position_route=true;<BR>
display_position_values=true;<BR>
display_position_markers=true;<BR>
display_position_circles=true;<BR>
display_position_distcircles=true;<BR>
display_position_scalar=100;<BR>

display_force_vecteurs=true;<BR>
display_force_values=true;<BR>
display_force_magcircles=true;<BR>
display_force_magcircles_scalar=500;<BR>
display_force_magcircles_neg_growth=true;<BR>
display_force_direction_arrows=true;<BR>
display_force_arrows_scalar=20;<BR>
display_force_arrows_min_size=3;<BR>

"auto", "revauto", "towards", "away"<BR>
display_force_arrows_direction="auto";<BR>	
display_force_fancy_arrows=false;<BR>
display_force_3d_arrows=true;<BR>
display_force_label_offset=5;<BR>
display_force_neg_z=true;<BR>
display_force_neg_changes_direction=false;<BR>


display_title=true;<BR>
display_grid=true;<BR>
display_legend_key=false;<BR>
display_color_scale=false;<BR>
display_color_scale_label=true;<BR>
display_axis_labels=true;<BR>
display_warnings=true;<BR>


display_origin_x=0;<BR>
display_origin_y=0;<BR>
display_display_origin=true;<BR>
display_noscale=true;<BR>
display_fixscale=false;<BR>
display_scale=100;<BR>
display_vecteur_scalar=1;<BR>
display_border=8;<BR>

