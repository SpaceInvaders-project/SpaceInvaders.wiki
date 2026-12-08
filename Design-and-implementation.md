# Design and Implementation 

Overall game design

The game uses a main loop which repeatedly processes player input, updates game objects, checks collision detection, draws the screen and controls the frame rate. a dictionary stores the changing game state, including the player, bullets, barriers, score, lives and game state.

Requirement 1 - Aliens

Three classes represent the alien types: SquidAlien, CrabAlien and OctopusAlien. They inherit from the shared Alien class, which avoids repeating image and rectangle setup code. A sprite group stores the fleet. The game finds the minimum left edge and maximum right edge of the fleet, reverses its direction at the window edges and moves every alien down.

get_alien_speed() uses the number of remaining aliens to increase fleet speed. An enemy-shot timer fires one red bullet from a randomly selected alien at regular intervals.

Requirement 2 - Defender

create_player() makes the defender collision rectangle and places it at the bottom centre. The game checks keyboard state every frame, which allows held Space to create repeated bullets. PLAYER_SHOT_INTERVAL limits the firing rate.

Player bullet collision uses pygame.sprite.spritecollideany() to find a hit invader. On a hit, the bullet and invader are removed and score points are added. Enemy bullets use colliderect() against the defender rectangle. A succesful hit reduces lives by one; respawn_player() restores the defender unless no lives remain.

Requirement 3 - Barriers

crate_barriers() creates four bunker-shaped barriers from many small pygame.Rect blocks. hit_barrier() checks one bullet against the blocks. On a collision, it removes both the bullet and one block. This same function is used in the player-bullet and enemy-bullet loops, so the barriers diminish from either direction.

## Integration decisions
-Barriers are checked before player/invader collision, so a barrier protects the object behind it.\
-The defender has a short respawn protection timer to avoid unfair immediate repeated hits.\
-The starfield is drawn first, so it stays behind all gameplay objects.\
-The game uses fallback alien/defender art if an image file is missing, preventing the game from crashing during testing.