Create trigger from code

public partial class Triggers : DbMigration
   {
       public override void Up()
       {
           Sql(
@"CREATE TRIGGER [dbo].[DeleteOrderCounsils]
  ON  [dbo].[OrderCounsils]
  AFTER DELETE 
AS 
BEGIN

   declare @OrderId int, @CounsilPriority smallint;
   select @OrderId=d.OrderId,@CounsilPriority=d.CounsilPriority FROM deleted d;
   SET NOCOUNT ON;

   UPDATE OrderCounsils Set CounsilPriority=CounsilPriority-1 where OrderId=@OrderId and CounsilPriority>@CounsilPriority

END", true);

           Sql(
@"CREATE TRIGGER [dbo].[DeleteOrderLocation]
  ON  [dbo].[OrderLocations]
  AFTER DELETE 
AS
BEGIN
    
    declare @OrderId int, @LocationPriority smallint; 
    select @OrderId=d.OrderId,@LocationPriority=d.LocationPriority FROM deleted d;
    SET NOCOUNT ON;

   UPDATE OrderLocations Set LocationPriority=LocationPriority-1 where OrderId=@OrderId and LocationPriority>@LocationPriority

END", true);

           Sql(
@"CREATE TRIGGER [dbo].[DeleteOrderOtherDeliveries]
  ON  [dbo].[OrderOtherDeliveries]
  AFTER DELETE 
AS
BEGIN
    
    declare @OrderId int, @OtherPriority smallint; 
    select @OrderId=d.OrderId,@OtherPriority=d.OtherPriority FROM deleted d;
    SET NOCOUNT ON;

   UPDATE OrderOtherDeliveries Set OtherPriority=OtherPriority-1 where OrderId=@OrderId and OtherPriority>@OtherPriority

END", true);

           //            Sql(
           //@"CREATE TRIGGER [dbo].[DeleteContact]
           //   ON  [dbo].[Contacts]
           //   instead of Delete
           //AS
           //BEGIN
           //    declare @ContactId int;
           //    select @ContactId=d.Id FROM deleted d;
           //    SET NOCOUNT ON;
           //    delete from UsersContacts where ContactId=@ContactId  or OwnerContactID=@ContactId     
           //    delete from Contacts where Id = @ContactId

           //END", true);
       }

       public override void Down()
       {
           Sql("DROP TRIGGER [dbo].[DeleteOrderCounsils]");
           Sql("DROP TRIGGER [dbo].[DeleteOrderLocation]");
           Sql("DROP TRIGGER [dbo].[DeleteOrderOtherDeliveries]");
           //Sql("DROP TRIGGER [dbo].[DeleteContact]");
       }
   }

rezord [2:16 PM]
Type add migration without any changes will create blank migration then you can write the create trigger code inside that migration
