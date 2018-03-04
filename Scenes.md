# Scenes
***
This is probably the most useful of all of these libraries
First you need to construct a new scene:
``scenes.newScene(name, track)``

``name`` is the unique identifier of the scene, It should be a string

``track`` is the background audio object the will loop while this scene is being render. It can be left nil

***
Methods of an instance of scene:


``scene:renderTo(funct, id, objTable)``

``funct`` is the function that be ran to render the obj

``id`` is the unique identifier of the object. This can be any value.

``objTable`` A table of details about what it being rendered. Can be referenced later by ``scenes[id].obj`` Can almost always be left nil. Used internally by the GUI library


``scene:removeObject(id)``

Removes the object with the ``id`` from ``scene``


``scene:setCurrent()``

Sets ``scene`` as the current scene and displays it


``scene:setCurrentGui()``

Sets the GUI ``scene`` as the current GUI and displays. GUI is an subtype of scene, this shouldn't be used with scenes that are not GUIs.


``scene:addFunct(funct, event)``

Sets ``funct`` to be what is called when ``event`` is pumped into the event queue while the ``scene`` is active.
**See NOTE header at bottom**
***
Functions of the scene library:


``scenes.setCurrentScene(scene)``

Sets ``scene`` as the current scene and displays it. Same as ``scene:setCurrent()``


``scenes.setGuiScene(guiscene)``

Sets ``guiscene`` as the current GUI scene and displays it. Same as ``scene:setCurrentGui()``


``scenes.removeGui()`` 

Removes the current GUI.


``scenes.renderTo(scene, funct, id)``

Renders ``funct`` to ``scene`` with the unique identifier ``id``. Same as ``scene:renderTo(funct, id)``

``objTable`` A table of details about what it being rendered. Can be referenced later by ``scenes[id].obj`` Can almost always be left nil. Used internally by the GUI library


``scenes.drawCurrentScene()``

Draws the current scene To the screen. **Used internally only, see scenes.draw**

``scenes.draw()``

Does all the handling for drawing scenes and GUIs to the screen. Needs to be in ``love.draw()``
***
## **NOTE**
In order for event handling to work, and in turn the guis to work, the ``love.run()`` function must be modified.
If you are not already overwriting the ``love.run()`` function, added the following to main.lua before any other function:

```
function love.run()
 
	if love.math then
		love.math.setRandomSeed(os.time())
	end
 
	if love.load then love.load(arg) end
 
	-- We don't want the first frame's dt to include time taken by love.load.
	if love.timer then love.timer.step() end
 
	local dt = 0
 
	-- Main loop time.
	while true do
		-- Process events.
		if love.event then
			love.event.pump()
			for name, a,b,c,d,e,f in love.event.poll() do
        --Tells Current Scene That an Event has occured
        if scenes.cScene then
          if scenes.cScene.events[name] then 
              scenes.cScene.events[name](a,b,c,d,e,f)
          end
        end
        if scenes.cGui then
          if scenes.cGui.events[name] then 
              scenes.cGui.events[name](a,b,c,d,e,f)
          end
        end
        
				if name == "quit" then
					if not love.quit or not love.quit() then
						return a
					end
				end
				love.handlers[name](a,b,c,d,e,f)
			end
		end
 
		-- Update dt, as we'll be passing it to update
		if love.timer then
			love.timer.step()
			dt = love.timer.getDelta()
		end
 
		-- Call update and draw
		if love.update then love.update(dt) end -- will pass 0 if love.timer is disabled
 
		if love.graphics and love.graphics.isActive() then
			love.graphics.clear(love.graphics.getBackgroundColor())
			love.graphics.origin()
			if love.draw then love.draw() end
			love.graphics.present()
		end
 
		if love.timer then love.timer.sleep(0.001) end
	end
 
end
```

**If you are already over writing ``love.run()``**

Then you have to add the following directly after ``for name, a,b,c,d,e,f in love.event.poll() do``:

```
        --Tells Current Scene That an Event has occured
        if scenes.cScene then
          if scenes.cScene.events[name] then 
              scenes.cScene.events[name](a,b,c,d,e,f)
          end
        end
        if scenes.cGui then
          if scenes.cGui.events[name] then 
              scenes.cGui.events[name](a,b,c,d,e,f)
          end
        end
```