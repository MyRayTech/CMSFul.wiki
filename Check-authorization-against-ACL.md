You are able to check if a user is authorized to see or use certain methods or functions.

From within a controller  

    $acl = $this->get('cms.acl');  
        if (!$acl->granted('admin.dashboard')) {  
            throw new AccessDeniedException('You do not have the required permission for this page.');  
        }  