The Goal:
Lots of different clearing and cutting strategies organized in a way that 
1) The user can correctly select and configure work-steps in an intuitive way
2) Developers can extend the range of possible solutions without inventing new GUI concepts, breaking the organization, or confusing the user

The Problem:  We can't foresee what the next developer will create.

Options:
1) **The button explosion** (Basically what we have now)
New operations are self-contained units of functionality.  Similar strategies have no connection to each other.  No method to convert one into another.  Icons propagate on the toolbar like horny rabbits.

2) **The 'Hierarchy'.**
New operations are self-contained units of functionality.  They are added to a limited (and controlled) set of categories that correspond to toolbars or sub-menus.  So we have a toolbar for 2D operations with icons for profile, engrave, etc.

3) **The 'strategy'.**
We have a limited and controlled set of meta-operations that come in flavors or 'strategies'  The 'operation' defines the user intent.  The 'strategy' defines the developers solution to achieve it.  When it comes to user intent, there are only a handful of things a user can do on a model.  We could debate for a while what they are and never reach perfect consensus but basically:
1. clear an sub-area of the model (pocket)
2. Cut around a shape (profile)
3. Follow a line (engrave)
4. Remove excess material between stock and model envelope (roughing)
5. Remove excess material between stock and model surface (finishing)
6. Plunge a cutter into a hole (Drill)
 
For each of these, there's many MANY strategies possible. The adaptive clearing guy would never add a new operation.  Instead, he'd add a new strategy to the 'roughing' operation.  Maybe also the 'pocket' op.

4) **The 'wonderful wizard of op'**
One button on the toolbar to 'add new operations...'  which launches a wizard to help the user create and configure a new op.  Created ops might not even have a type.