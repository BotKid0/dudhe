local ts = game:GetService("TweenService")
local rs = game:GetService("RunService")
local rep = game:GetService("ReplicatedStorage")
 
local rayParams = RaycastParams.new()
rayParams.IgnoreWater = true
 
local function tween(o, t, g)
    local tw = ts:Create(o, TweenInfo.new(t), g)
    tw:Play()
    return tw
end
 
local function buildState()
    return {
        enabled = false,
        cooling = false,
        hovering = false,
        hoverUnlocked = true
    }
end
 
function module.init()
    local player = game:GetService("Players").LocalPlayer
    local gui = player:WaitForChild("PlayerGui"):WaitForChild("TankGui")
    local button = gui:WaitForChild("FireButton")
    local studs = button:WaitForChild("Studs")
    local textFire = button:WaitForChild("Fire")
    local cooldownDark = button:WaitForChild("CooldownDark")
 
    local events = rep:WaitForChild("Events")
    local remotes = events:WaitForChild("Remotes")
    local tankFireEvent = remotes:WaitForChild("Effects"):WaitForChild("TankFireEvent")
    --varialbes
    local modules = rep:FindFirstChild("Modules")
    local Core = modules:FindFirstChild("Core")
    local assets = rep:WaitForChild("Assets")
    local soundsRoot = assets:FindFirstChild("Sounds")
    local Core_sounds = require(Core:FindFirstChild("Util").Core_Sounds)
    --finds my sound service (make it to optimize .Ended deletion for optimization)
    local cam = workspace.CurrentCamera
    local mouse = player:GetMouse()
 
    local ogTxtPos = textFire.Position
    local posTxt = UDim2.new(0.216,0,0.075,0)
    local downPos = UDim2.new(0.5,0,0.858,0)
    local upPos = UDim2.new(0.5,0,0.817,0)
    local baseSize = button.Size
    --states the positions that are needed
    local state = buildState() --returns table to describe the states of the button
 
    local function hoverIn()
        if not state.hoverUnlocked then return end
        if not state.enabled then return end
        if state.hovering then return end -- these ^^ returns ends are to make sure hover isnt disabled (i just thought it looked better)
        state.hovering = true  --enables the hovering state
        Core_sounds:PlayC(soundsRoot.UI.UI_Hover, workspace) --plays sound from my sounds serivce
        tween(button, .15, {
            Size = UDim2.new(baseSize.X.Scale * 1.1, baseSize.X.Offset, baseSize.Y.Scale * 1.1, baseSize.Y.Offset), --tweens it using a tween it 1.1x function
            Rotation = 6
        })
    end
 
    local function hoverOut()
        if not state.hovering then return end
        state.hovering = false
        tween(button, .15, {Size = baseSize, Rotation = 0}) -- returns the hover effects back to normal (size back to base, rotation back to 0)
    end
 
    local function Shake()
        local orig = cam.CFrame
        local t = 0
        local dur = .5
        local intensity = 8.6
        local freq = 25
        local id = "tankshake"
 
        rs:BindToRenderStep(id, Enum.RenderPriority.Camera.Value + 1, function(dt)  -- id is the name needed to bind (or id), render priority helps not to be janky shaking
            t += dt
            local p = t / dur
            if p >= 1 then
                rs:UnbindFromRenderStep(id) -- if stopping shake, it unbinds make reducing lag
                cam.CFrame = orig
                return -- stops the function
            end
            local fall = 1 - p
            cam.CFrame = orig * CFrame.new(
                math.noise(t * freq, 0) * intensity * fall, -- intensity is the amplifier
                math.noise(0, t * freq) * intensity * fall,
                math.noise(t * freq, t * freq) * intensity * fall
            )
        end)
    end
 
    local function cooldown()
        state.hoverUnlocked = false --when on cooldown it looks better to disable hover effects
        hoverOut() --if needded goes back to normal
        tween(cooldownDark, .2, {BackgroundTransparency = .5}) -- make a tween, adding a black effeect to it
        tween(button, .4, {Position = downPos}) -- it goes down a bit from the og pos, it looks nice
        tween(studs, .2, {ImageTransparency = 1}) -- the image goes away
        task.wait(.2)
        studs.Visible = false -- visible false to the studs
        tween(textFire, .4, {Position = posTxt}) -- the text goes to center itself
        task.wait(.4) 
 
        local cd = 4
        local endTime = tick() + cd 
        while true do
            local r = endTime - tick() 
            if r <= 0 then break end -- if cooldown time is over it ends
            textFire.Text = string.format("%.1f", r) --formats to 0.1, 1.40 etc
            task.wait(.1)
        end
 
        studs.Visible = true --turns studs back on
        tween(button, .4, {Position = upPos}) -- reverts
        --essentially the rest of this code is reverting
        tween(cooldownDark, .2, {BackgroundTransparency = 1})
        textFire.Text = "FIRE"
        tween(studs, .2, {ImageTransparency = 0})
        task.wait(.1)
        tween(textFire, .4, {Position = ogTxtPos})
        state.hoverUnlocked = true
    end
 
    local function fire()
        if not state.enabled then return end
        if state.cooling then return end
        state.cooling = true
 
        Shake()
 
        task.spawn(function()
            local tankValue = player:FindFirstChild("TankValue") -- finds if their in the tank or not
            if not tankValue then
                state.cooling = false
                return
            end
 
            local tank = tankValue.Value -- finds objectvalue value
            if not tank then
                state.cooling = false 
                return -- if not tank returns the function
            end
 
            local barrel = tank.TopTank.barrel
            local prim = barrel.BarrelEffects -- fids the effects stuff
 
            local forward = prim.CFrame.LookVector
            local origin = prim.Position + forward * 5
            local dir = forward * 5000
 
            rayParams.FilterDescendantsInstances = {tank}
            local result = workspace:Raycast(origin, dir, rayParams) --begins to raycast using our lookvector of the barrel and use direction
 
            local hitPos = result and result.Position or origin + dir
            local hitNormal = result and result.Normal or Vector3.new()
            local hitPart = result and result.Instance or nil
 
            tankFireEvent:FireServer(hitPos, hitNormal, hitPart) -- fire to the server, which reads the tanks call, and adds an serversided explosion
            cooldown() -- begins to cooldown
            state.cooling = false
        end)
    end
 
    button.MouseEnter:Connect(hoverIn)
    button.MouseLeave:Connect(hoverOut)
    button.Activated:Connect(fire) -- we connect everything ^^^
 
    player.ChildAdded:Connect(function(c) -- gives them the option to fire, prompting the button
        if state.enabled then return end
        if c:IsA("ObjectValue") and c.Name == "TankValue" then
            state.enabled = true
            button.Position = UDim2.new(0.492, 0, 1.1, 0)
            button.Visible = true
            textFire.Text = "FIRE"
            textFire.Position = posTxt
            studs.ImageTransparency = 1
            studs.Visible = true
            cooldownDark.Visible = true
            cooldownDark.BackgroundTransparency = .5
            tween(button, .5, {Position = upPos})
            task.wait(.49)
            tween(studs, .6, {ImageTransparency = 0})
            tween(textFire, .4, {Position = ogTxtPos})
            tween(cooldownDark, .2, {BackgroundTransparency = 1})
        end
    end)
 
    player.ChildRemoved:Connect(function(c) -- if the tank is leave, it removes itself
        if c.Name == "TankValue" and state.enabled then
            state.enabled = false
            state.cooling = false
            state.hoverUnlocked = true
            hoverOut()
            tween(button, .4, {Position = UDim2.new(0.492, 0, 1.1, 0)})
            tween(cooldownDark, .3, {BackgroundTransparency = .5})
            tween(studs, .3, {ImageTransparency = 1})
            task.wait(.3)
            button.Visible = false
        end
    end) 
end
module.init()
return module
